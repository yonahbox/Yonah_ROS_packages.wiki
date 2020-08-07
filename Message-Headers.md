# Overview

Every message transmitted across the OGC's links come with their own message headers. A breakdown of the headers is as shown:

![Message-Headers](images/ogc/development/despatchers/message-headers/message-headers.png)

| Header Name | Description |
|-------------|-------------|
| Rockblock Prefix | Serial number of receipient Rockblock. This prefix is attached **only** when sending messages using the RB-2-RB method over the SBD Link<br>When sending a binary compressed regular payload, the Rockblock Prefix takes the following form: **"RB" + <serial number of recipient Rockblock>** in bytes form.<br>When sending other messages, the Rockblock Prefix takes the following form: **"RB00" + <serial number of recipient Rockblock>**, in plaintext. |
| Msg Prefix | Lists the category which the message falls under (see "Message Types" section below) |
| Device Type | Type of device that the message originated from.<br>1 = Originated from aircraft, 0 = originated from GCS.
| System ID (SYS ID) | ID that is associated with the aircraft or GCS.<br>E.g. if the message originated from Aircraft 2, then this field contains "2". |
| UNIX Timestamp | Contains the UNIX Timestamp _at the time when the message was transmitted from the aircraft_. |
| Payload | Main Payload |

>**Important**
>
>The entire message -- including its headers -- should not exceed 50 bytes.

# Message Types

Currently, OGC supports the following message types:

| Msg Type | Description                                                                             |
|----------|-----------------------------------------------------------------------------------------|
| a        | Acknowledgements. Sent by aircraft to acknowledge G2A commands                          |
| m        | Mission sync. Used when syncing mission/waypoint files over air and ground (**_beta_**) |
| r        | Regular payload                                                                         |
| s        | Statustext messages. Used to interpret Ardupilot Statustexts                            |
| i        | Info level commands/messages. Reserved for any messages that don't fall into any of the msg types above. Also used for most G2A commands |
| w        | Warn level commands/messages                                                            |
| e        | Error level commands/messages                                                           |

See the [full message list](Full-Message-List) to see which message types does each message fall under

# Code Architecture

The Rockblock Prefix is handled within the SBD Link Node. See the [SBD Link Documentation](SBD-Link#binary-compression-of-regular-payload) on how the prefix is added.

The rest of the headers are handled by the despatcher nodes.

Attaching headers to outgoing messages is done prior to being published to any of the link topics. In air despatcher, this is handled by `attach_headers`. In ground despatcher, this is handled by `handle_outgoing_messages`. The variables that store outgoing message headers are:

* **severity**: Msg Prefix. Passed as a parameter to `attach_headers`. (@TODO: Rename this variable; the msg prefix isn't really a severity level since it contains prefixes like "statustext" and "regular")
* **self._is_air**: Device Type. Hardcoded into air/gnd despatcher
* **self._id**: SYS ID. Passed to the despatcher as a rosparam
* The UNIX Timestamp is calculated directly using rospy's gettime function

Headers of incoming messages is handled by `check_incoming_msgs` in both air and gnd despatchers. The function will first check the timestamp and reject any "old" messages, before stripping out the headers. Note that any messages which do not follow the header conventions will be automatically rejected with an "Invalid Message Format" error

# Adding a new header

If the header is unlikely to change during runtime (e.g. AG ID and NO), initialize it in the **\_\_init\_\_** function of the despatchers

If the header is likely to change during runtime (e.g. msg prefix), pass them as parameters to the respective handler functions (e.g. `attach_headers` for air despatcher)

Update the handler functions accordingly to accomodate the new header