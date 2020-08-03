# Introduction

This is the link which communicates over Iridium Short-Burst-Data (SBD) Satellite Telemetry.

The SBD Link capitalizes on Iridium's global coverage to allow communication from anywhere across the globe. It is designed to allow communication in regions without cellular coverage.

The main drawbacks of the SBD Link are:

* High cost: Each message costs an average of 0.1 GBP (or 0.13 USD)
* High latency: Connections to the Iridium constellation can fail for a variety of reasons, resulting in a practical latency of 3 - 5 minutes between each successful message

Because of this, the SBD link should not be relied on as a reliable, low latency link (that job goes to the Telegram and SMS links). Instead, it is a last-resort link in extreme circumstances (e.g. when cellular connection is lost)

# Overview

## Hardware Requirements

A pair of [Rockblock 9603](https://www.rock7.com/products/rockblock-9603-compact-plug-play-satellite-transmitter) modems are required to communicate over the Iridium constellation.

![Rockblock 9603](images/development/sbd-link/9603.jpeg)

One Rockblock is installed on the aircraft, and connected to the companion computer's USB port through a [FTDI-USB cable](https://www.rock7.com/shop-product-detail?productId=54). The other Rockblock is connected to the GCS USB port using a similar cable. Make sure that both Rockblocks have a clear view of the sky during operation.

>**Important**: Make sure that the companion computer's USB port is configured to handle the current demands of the Rockblock - the max current drawn by the modem is 450mA. For more information, refer to the technical specifications of the 9603 on Rock Seven's website

The SBD code communicates with the Rockblocks by sending AT commands through the USB serial ports, using the [pySerial library](https://pythonhosted.org/pyserial/)

## Communication methods

The SBD Link communicates via two methods: **Server Method** and **RB-2-RB method**

1. **Server Method**: Communication is done via the Rock 7 servers. The air Rockblock sends and receives messages from the Rock 7 servers, and the ground extracts data from the server without using a Rockblock. Used if cellular connection on the ground side is reliable
2. **RB-2-RB Method**: Rockblock-to-Rockblock method.; messaging is done between the air and ground Rockblocks. Used when there is no cellular connection on the ground side.

The following diagrams, taken from PaulZC's [Iridium 9603 Beacon Project](https://github.com/PaulZC/Iridium_9603_Beacon), are a good visualization of how the two methods work (imagine that the balloon is our aircraft, and the laptop is our ground):

**Server Method (with internet)**:

![Server Method](images/development/sbd-link/Beacon_with_Internet.jpeg)

**RB-2-RB Method (without internet)**:

![RB-2-RB Method](images/development/sbd-link/Beacon_without_Internet.jpeg)

@TODO: Replace with our own image

Rockblock and Iridium use the following nomenclature for outgoing and incoming messages:

* **Mobile-Originated (MO)**: Messages that are outgoing (originate) from the Rockblock modem
* **Mobile-Terminated (MT)**: Messages that are incoming (terminate) to the Rockblock modem

These terms are used throughout the SBD code, unless it leads to ambiguity - in which the terms "outgoing" and "incoming" are used instead.

# Code architecture

The SBD handlers are placed in the **sbd** package, and split into two nodes: **sbd_air_node** and **sbd_gnd_node**. As their names suggest, the former should be run on the air side, and the latter on the ground side.

Unlike the Telegram and SMS nodes, which send and receive messages on an on-demand basis, the SBD link works on a **scheduled mailbox check basis**. This is because each mailbox check costs 1 credit, regardless of whether any data was transferred during the session.

> A mailbox check refers to the Rockblock modem establishing a session with the Iridium Constellation, to either send messages or check for incoming messages. The modem does not receive notifications for incoming messages, rather, they need to be requested, or "pulled" from the satellite via a mailbox check

The implications of this design is that (1) There is an expected latency between when a outgoing message is received by the SBD node to when it is actually delivered to the Iridium constellation, and (2) There is a significant delay between the reception of each incoming message, so as to avoid cost overruns. A time interval of 5 - 10 minutes between each mailbox check is recommended.

## SBD Air Node

The SBD Air Node forms the bridge between the air despatcher and the aircraft Rockblock modem. It performs scheduled mailbox checks to receive MT messages, and send MO messages.

### Sending MO messages

The SBD Air node subscribes to the **ogc/to_sbd** topic to receive messages from the air despatcher. These messages are handled in the callback function `sbd_get_mo_msg`. If the messages are accepted, they are placed in a local MO msg buffer `self._buffer` in preparation to be pushed out to the modem (and subsequently the Iridium constellation) during the next scheduled mailbox check.

* The function checks the incoming message's msg prefix against the message that is already residing in the local MO buffer, if any.
* If the incoming msg prefix is the same or higher priority, then it overwrites the buffer
* Otherwise, the incoming message gets rejected
* The priority level of each msg prefix is stored in `self._msg_priority`

After the message is successfully written to the local MO buffer, it will be pushed to the Rockblock in the next scheduled mailbox check, which is handled by `sbd_check_mailbox`.

* The function first obtains the serial number of the ground Rockblock. This is required if using RB-2-RB comms
* It then checks whether the message is a regular payload; this is to determine whether binary compression of the message is required.
* The actual mailbox check is then performed by calling the pyRockblock library
* After the mailbox check is complete, the function checks if any new messages have entered the local MO buffer. If no new messages were received, the local MO buffer is cleared

> **Note**: If the mailbox check fails, the current SBD logic does not attempt to re-deliver the message, and will simply drop it. This is to prevent hogging of the local MO buffer

### Receiving MT messages/performing mailbox checks

Receiving MT messages are done during the scheduled mailbox checks. Unlike Telegram/SMS links, which have separate functions for sending and receiving messages, the SBD link performs both actions within the same function: `sbd_check_mailbox`

The function is called at regular intervals (regulated by the `self._interval` variable) by the rospy Timer.

> It is recommended to set this interval to anywhere between 5 - 10 minutes, so as to balance between reliability and cost of operating the link.

The way the function operates has already been described in the "Sending MO messages" category: The actual mailbox check is performed by calling the pyRockblock library. The pyRockblock library then calls the corresponding callback functions within the SBD Air Node depending on whether the mailbox check was successful

* If mailbox check is successful, the `rockBlockRxReceived` function is called, which publishes any received MT message to the air despatcher
* If mailbox check is unsuccessful, the `rockBlockSignalFail` or `rockBlockRxFailed` functions are called. The error messages are logged, but not passed to the air despatcher

> Mailbox checks can fail for a variety of reasons. The most common is insufficient signal strength; this occurs when the Rockblock is unable to contact the Iridium constellation. The likelihood of a signal failure increases when the view of the sky is more restricted.
>
> In addition, failures can happen when the Iridium constellation is congested, or when there is inter-satellite handoff.

## SBD Gnd Node

The SBD Gnd Node is the corresponding ground node that handles all communication on the SBD link. Unlike the SBD Air Node, which only communicates via an air Rockblock, the ground node communicates via both the Internet (server method) and the ground Rockblock (RB-2-RB method).

To communicate via RB-2-RB, the SBD Gnd Node interacts with the ground Rockblock the same way the air node interacts with the aircraft Rockblock. Because of this, the gnd node inherits most of the code from the air node for this purpose.

The difference between both nodes comes in when the server method is employed.

### Sending outgoing messages

The SBD Gnd node subscribes to the **ogc/to_sbd** topic to receive messages from the gnd despatcher. These messages are handled in the callback function `send_msg`

* The function first tries to send the message by doing a HTTP post to the Rock Seven server. This is done via the python Requests library. The documentation on posting to the Rock Seven server can be found [here](https://docs.rockblock.rock7.com/reference#testinput).
* Should the above fail, the function falls back on the ground Rockblock. It calls the `sbd_get_mo_msg` function to write the message to the local MO buffer, to be sent in the next scheduled mailbox check.

### Receiving incoming messages

This is handled by the `recv_msg` function, which is called using rospy Timer.

If the RB-2-RB method is used, `recv_msg` will call `sbd_check_mailbox` to perform a mailbox check, with the rest of the steps being similar to the sbd air node.

If the server method is used, the function will need to obtain data from the Internet.

* The air Rockblock should be configured beforehand (via the Rock 7 admin console) to send messages to a web hosting solution of our choice. In Yonah's application, an AWS EC2 Server is used
* The web hosting solution should also be configured to receive and store the information accordingly. Yonah's AWS instance is pre-configured with apache cgi-bin to receive data from the Rock 7 servers via HTTP Webhook (@TODO: Add link to script)
* Yonah's AWS Instance stores the incoming data in a file called `/satcomms_server/buffer.txt`

> Note: The file in Yonah's AWS Instance has a buffer size of 1. It gets overwritten each time new data is received from the aircraft. Hence, the time interval between each request to the AWS Instance should ideally be lower than the interval between mailbox checks of the air Rockblock

The official documentation for receiving messages via HTTP Webhook is [here](https://docs.rockblock.rock7.com/reference#receiving-mo-messages-via-http-webhook)

@TODO: Add diagram to explain flow of data from Rock 7 to AWS to Gnd

To obtain data via the server method, `recv_msg` does the following:

* Establish a ssh connection (using paramiko) to the AWS EC2 Instance on initialization
* Receive incoming messages via the ssh connection
* Any time the ssh connection gets broken, it prompts the node to switch to the RB-2-RB method. The switching logic will be elaborated in greater detail below.

## pyRockblock Library

# Misc

## Binary Compression of Regular Payload

## Handling the RB-2-RB Method

# Resources

* [Rockblock Official Documentation](https://docs.rockblock.rock7.com/docs)
* [Makersnake's pyRockblock Tutorial](http://makersnake.com/rockblock/)