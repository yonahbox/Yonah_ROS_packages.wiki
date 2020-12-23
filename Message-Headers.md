# Overview

Every message transmitted across the OGC's links come with their own message headers. A breakdown of the headers is as shown:

![Message-Headers](images/ogc/development/despatchers/message-headers/message-headers.png)

| Header Name | Description |
|-------------|-------------|
| Rockblock Prefix | Serial number of receipient Rockblock. This prefix is attached **only** when sending messages using the RB-2-RB method over the SBD Link<br>When sending a binary compressed regular payload, the Rockblock Prefix takes the following form: **"RB" + serial number of recipient Rockblock** in bytes form.<br>When sending other messages, the Rockblock Prefix takes the following form: **"RB00" + serial number of recipient Rockblock**, in plaintext. |
| Msg Prefix | Lists the category which the message falls under (see "Message Types" section below) |
| Device Type | Type of device that the message originated from.<br>1 = Originated from aircraft, 0 = originated from GCS.
| System ID (SYS ID) | ID that is associated with the aircraft or GCS.<br>E.g. if the message originated from Aircraft 2, then this field contains "2". |
| UUID | Universally Unique Identifier. An ID used to track Ground-to-Air commands and incremented by one for each new G2A command.<br>Used in [Feedback Message System](Feedback).<br>For non-G2A commands, this field is always zero |
| UNIX Timestamp | Contains the UNIX Timestamp _at the time when the message was transmitted from the aircraft_. |
| Payload | Main Payload |

>**Important**
>
>The entire message -- including its headers -- should not exceed 50 bytes (this bottleneck is set by SBD, which expends 1 credit for every 50 bytes sent)

# Message Types

Currently, OGC supports the following message types:

| Msg Type | Description                                                                             |
|----------|-----------------------------------------------------------------------------------------|
| a        | Acknowledgements. Sent by aircraft to acknowledge G2A commands                          |
| h        | Heartbeat messages. Sent by GCS to let aircraft know that ground side is alive          |
| m        | Mission sync. Used when syncing mission/waypoint files over air and ground              |
| r        | Regular payload                                                                         |
| s        | Statustext messages. Used to interpret Ardupilot Statustexts                            |
| i        | Info level commands/messages. Reserved for any messages that don't fall into any of the msg types above. Also used for most G2A commands |
| w        | Warn level commands/messages                                                            |
| e        | Error level commands/messages                                                           |

# Code Architecture

## Rockblock Prefix

The Rockblock Prefix is handled within the SBD Link Node. See the [SBD Link Documentation](SBD-Link#binary-compression-of-regular-payload) on how the prefix is added.

## Headers Module

The rest of the headers are handled by the **headers** module, located within the **scripts** folder of the **despatcher** package. The headers module is called by the despatchers to process incoming/outgoing messages. The list of functions and classes in the headers module are:

* **new_msg_chk**: A class to monitor the timestamp of the last received message
* **is_new_msg**: Function that takes in the timestamp and sysid of an incoming message, check the timestamp against the timestamp of the last received message for that sysid. Returns True if incoming message timestamp is newer than that of the last received message.
* **split_headers**: Take in a message that has headers attached, split the message into the payload + headers. Returns the headers, along with a list containing the payload split into words. Return None if message is of an invalid format.
* **attach_headers**: Take in a list of prefixes, a list of suffixes, and the payload. Return the payload with all headers attached. Return None if the headers are invalid.

## Outgoing messages

Attaching headers to outgoing messages is done prior to being published to any of the link topics. In air despatcher, this is handled by `_attach_headers`. In ground despatcher, this is handled by `handle_outgoing_messages`. These functions call `attach_headers` from the headers module.

The variables in the despatcher nodes that store outgoing message headers are:

* **self._is_air**: Device Type. Hardcoded into air/gnd despatcher
* **self._id**: SYS ID. Passed to the despatcher as a rosparam
* The msg type prefix is declared as a character immediately prior to being passed to `attach_headers`
* The UUID is taken from the uuid field in the LinkMessage msg
* The UNIX Timestamp is calculated directly using rospy's gettime function

## Incoming messages

Headers of incoming messages are handled by `check_incoming_msgs` in both air and gnd despatchers. The function will first check the timestamp and reject any "old" messages by utilizing the `new_msg_chk` class from the headers module. Next, the headers are stripped out by calling `split_headers` from the headers module.

Note that any messages which do not follow the header conventions will be automatically rejected with an "Invalid Message Format" error

# Adding a new header

If the header is unlikely to change during runtime (e.g. AG ID and NO), initialize it in the `\_\_init\_\_` function of the despatchers

If the header is likely to change during runtime (e.g. msg prefix), pass them as parameters to the respective handler functions (e.g. `attach_headers` for air despatcher)

Update the `split_headers` and `attach_headers` functions in the headers module to accomodate the new header, as well as the places in the despatcher nodes which call these functions. The **PREFIX_COUNT** and **SUFFIX_COUNT** at the top of the headers module should also be modified accordingly.

Next, update all other places which may use the headers (e.g. regular payload module, SBD) @TODO: Consolidate the regular payload and SBD header handling into the headers module.