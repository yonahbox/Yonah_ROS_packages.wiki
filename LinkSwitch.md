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

The switcher monitors incoming data from each link by subscribing to the **ogc/from_telegram** and **ogc/from_sms** topics. When incoming data from a particular client is received, a trigger is sent to the watchdog instance for that link to reset itself.

When the watchdog instance for a particular client reaches zero, a link switch is triggered by modifying the **self._link** variable within the watchdog instance. At the same time, a notification is published to the despatchers informing them of the link switch. This notification uses the following format:

* <"client sysid"> + <"target link to switch to">

### Despatcher Nodes

### Parameters to be tuned

# Optimizations

## Telegram

## SMS