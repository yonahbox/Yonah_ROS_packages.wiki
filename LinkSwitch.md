# Introduction

Yonah's Intelligent Link Switching algorithms are designed to dynamically toggle between the SBD, SMS and Telegram links during runtime, for both air and ground.

## Link Switch Overview

By default, the OGC starts with Telegram as the active link. When Telegram fails, the active link switches to SMS, which in turn switches to SBD as the final backup.

![linkpriority](images/ogc/development/linkswitch/linkpriority.png)

The direction from Telegram to SBD (highest to lowest priority link) is defined as "downstream", while the reverse direction is "upstream".

>  **Note**
>
> In the current iteration of link switching, SBD link is assumed to always work (i.e. no logic is implemented to handle an SBD link failure)

## Failure Types

When a link is unable to send or receive messages within a pre-defined time, it is deemed to have failed, and a link switch will occur.

There are two types of failures which can trigger a link switch; **local** and **remote** failure. E.g. from the perspective of the ground side, a failure on the ground side is a local failure while a failure on the air side is remote. On the other hand, a failure on the air side is a local failure from the perspective of the air side.

The link switch logic needs to handle both local and remote failures. It does this using two sets of algorithms: A **baseline** to handle all scenarios, and a series of **optimizations** to speed up the baseline.

# Baseline

## Baseline Overview

The baseline algorithm is designed to handle both local and remote failures. It works in a similar way to how most MAVlink based Ground Control Stations define link health - **when no data is received from the remote end within a pre-defined time interval, the link is deemed to have failed**.

When a link fails, a switch is triggered to the next downstream link. While on a downstream link, all upstream links are periodically "pinged" to check for incoming data. When incoming data is received, a switch will be made back to the upstream link.

![linkpriority](images/ogc/development/linkswitch/linkswitch-statemachine.png)

>  **Note**
>
> While the state machine above is generally true for both air and ground side, there is a slight modification to the ground side to handle multiple aircraft; this will be explained in the next section.

## Baseline code architecture

### Switcher Node

The bulk of the link switch baseline algorithm is located in the switcher node, within the despatcher package. The node is in charge of the countdown timer (defined as a "watchdog" within the code) and the monitoring of incoming data from the links.

The switcher maintains a watchdog instance for each client; e.g. if 1 ground operator communicates with 3 aircraft, then the switcher node on the ground side will maintain 3 watchdogs. The switcher node on each aircraft maintains only 1 watchdog timer (since there is only 1 ground). 

The switcher monitors incoming data from each link by subscribing to the `ogc/from_telegram` and `ogc/from_sms` topics. When incoming data from a particular client is received, a trigger is sent to the watchdog instance for that link to reset itself.

When the watchdog instance for a particular client reaches zero, a link switch is triggered by modifying the `self._link` variable within the watchdog instance. At the same time, a notification is published to the despatchers (through the `ogc/from_switcher` topic) informing them of the link switch. This notification uses the following format:

* <"client sysid"> + <"target link to switch to">

### Air despatcher

The air despatcher subscribes to the `ogc/from_switcher` topic, which is monitored by the `check_switcher` function. The notifications from the switcher are used to control the time interval of each regular payload handler (there are 3 handlers, one for each link), and start/stop them if necessary.

> **Note**
>
> As the current design assumes only one GCS, the "client sysid" field in the switcher notification is ignored by the air despatcher. It is possible to expand the air despatcher link switching logic to accomodate for multiple GCS scenarios (in which the design will look similar to the ground despatcher multi-aircraft handling), but this is not on the to-do list yet.

### Ground despatcher

Similar to the air despatcher, the ground despatcher subscribes to the `ogc/from_switcher` topic, which is monitored by the `check_switcher` function. However, there are two major differences:

1. As the ground side does not send regular payload, a heartbeat message is sent instead. Heartbeats have similar [message headers](Message-Headers) as other messages, with a "h" msg prefix and "HB" in the data field.

> It is possible that in the future, a "regular payload" sort of message can be transmitted from the ground side (e.g. to inform aircraft of the ground's location)

2. To accomodate multi-aircraft handling, a `aircraft` class is used to monitor the link status and send heartbeats for each aircraft. An instance of this class is created for each aircraft being monitored.

When `check_switcher` receives a notification from switcher, it checks the client (aircraft) sysid and passes the notification to the appropriate aircraft instance. The instance switches the link of that particular aircraft, changing the time intervals of each heartbeat handler and starting/stopping them if necessary. This means it is possible for multiple aircraft instances to be on different links, e.g. The GCS talks to Aircraft 1 over Telegram and Aircraft 2 over SBD.

> The aircraft instance only handles heartbeats and link switching for now. In the future, it could be expanded to handle more aircraft-specific jobs (e.g. sending non-heartbeat messages); this will make the despatcher code cleaner.

# Optimizations

As the baseline algorithm is reactive, the switch only happens after a failure has occured (similar to the P term in a PID controller). E.g. when aircraft loses internet connection and stops sending and receive messages over Telegram, the watchdog on both sides will count down to zero before switching to SMS. Naturally, there will be delays involved.

To speed up the response time to failure, optimizations are added to the linkswitch code. They exploit the speed of detecting a local failure, as well as predictive control (similar to the "D" in a PID controller) to trigger a link switch earlier.

## Telegram

**Monitoring of router RSSI**

The switcher node monitors the router's RSSI value using the RuTOS module. The monitoring is done in `monitor_router`. The RSSI value or status will be used to determine whether a local failure (due to lost internet or gsm connection) has occured, which will trigger an immediate link switch away from Telegram.

> **TO-DO**
>
> The RSSI detection algorithm should be modified to predict potential drops in RSSI, instead of simply reacting to a low RSSI value; an approximation of RSSI signal behaviour is required. This will serve as the predictive "D" term for the overall linkswitch algorithm as mentioned above.

**Timeout**

The switcher node monitors any feedback messages from the telegram API when sending a message over Telegram. The Telegram link node collects these feedback messages and sends them over the `ogc/to_switcher_telegram` topic to the switcher node. If the feedback for a particular message is not received by the node within 5 seconds of attempting to send the message, a "Timeout" will occur.

When N successive "Timeout" messages (tracked using `self._timeout_counter``; see [Optimizations](#optimizations-1)) in a row are received, a link switch is triggered immediately.

## SMS

**Monitoring of router feedback**

The switcher node monitors any feedback messages from the router's gsmctl system when sending a message over SMS. The SMS link node collects these feedback messages and sends them over the `ogc/to_switcher_sms` topic to the switcher node. If a "Timeout" or other error message occurs, it means a local failure has occurred (e.g. router has lost connection, SIM card has run out of credits).

A problem with the RUT955 router is that the router timeout is blocking and we will not be able to use other gsmctl functions such as reading messages or checking the RSSI after that happens. To counter this, we stop the functions which rely on gsmctl for 8 minutes before trying again. 

# Parameters to be tuned

## Baseline

**Watchdog time**: Time (seconds) for watchdog on each link to count down to zero. List of 3 integers (one for each link). Defined as `self._max_time` in the watchdog class within the switcher node. Note that a separate instance of this list will be defined for each client (e.g. 2 instances will be called for one GCS communicating with 2 aircraft)

## Optimizations

**RSSI threshold**: Threshold RSSI value below which router connectivity is considered low, and a link switch is triggered. Threshold is determined in `monitor_router`. It is recommended to set this threshold to -85, which is defined as a poor connection in [Teltonika's guide](https://wiki.teltonika-networks.com/view/Mobile_Signal_Strength_Recommendations#4G_.28LTE.29).

**Telegram timeout counter**: Number of "Timeout" messages in a row to be received by the switcher node before a link switch is triggered. Defined as `self._timeout_counter` in switcher node, with the threshold set in `LinkSwitchTimeout.time`in the Telegram Link node. 