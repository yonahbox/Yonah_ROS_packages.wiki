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

![Rockblock 9603](images/ogc/development/sbd-link/9603.jpeg)

One Rockblock is installed on the aircraft, and connected to the companion computer's USB port through a [FTDI-USB cable](https://www.rock7.com/shop-product-detail?productId=54). The other Rockblock is connected to the GCS USB port using a similar cable. Make sure that both Rockblocks have a clear view of the sky during operation.

>**Important**
>
>Make sure that the companion computer's USB port is configured to handle the current demands of the Rockblock - the max current drawn by the modem is 450mA. For more information, refer to the technical specifications of the 9603 on Rock Seven's website

The SBD code communicates with the Rockblocks by sending AT commands through the USB serial ports, using the [pySerial library](https://pythonhosted.org/pyserial/)

## Communication methods

The SBD Link communicates via two methods: **Server Method** and **RB-2-RB method**

1. **Server Method**: Communication is done via the Rock 7 servers. The air Rockblock sends and receives messages from the Rock 7 servers, and the ground extracts data from the server without using a Rockblock. Used if cellular connection on the ground side is reliable
2. **RB-2-RB Method**: Rockblock-to-Rockblock method.; messaging is done between the air and ground Rockblocks. Used when there is no cellular connection on the ground side.

The following diagrams, taken from PaulZC's [Iridium 9603 Beacon Project](https://github.com/PaulZC/Iridium_9603_Beacon), are a good visualization of how the two methods work (imagine that the balloon is our aircraft, and the laptop is our ground):

**Server Method (with internet)**:

![Server Method](images/ogc/development/sbd-link/Beacon_with_Internet.jpeg)

**RB-2-RB Method (without internet)**:

![RB-2-RB Method](images/ogc/development/sbd-link/Beacon_without_Internet.jpeg)

@TODO: Replace with our own image

Rockblock and Iridium use the following nomenclature for outgoing and incoming messages:

* **Mobile-Originated (MO)**: Messages that are outgoing (originate) from the Rockblock modem
* **Mobile-Terminated (MT)**: Messages that are incoming (terminate) to the Rockblock modem

These terms are used throughout the SBD code, unless it leads to ambiguity - in which the terms "outgoing" and "incoming" are used instead.

# Code architecture

The SBD handlers are placed in the **sbd** package, and split into two nodes: **sbd_air_node** and **sbd_gnd_node**. As their names suggest, the former should be run on the air side, and the latter on the ground side.

Unlike the Telegram and SMS nodes, which send and receive messages on an on-demand basis, the SBD link works on a **scheduled mailbox check basis**. This is because each mailbox check costs 1 credit, regardless of whether any data was transferred during the session.

> **Note**
>
> A mailbox check refers to the Rockblock modem establishing a session with the Iridium Constellation, to either send messages or check for incoming messages. The modem does not receive notifications for incoming messages, rather, they need to be requested, or "pulled" from the satellite via a mailbox check

The implications of this design is that (1) There is an expected latency between when a outgoing message is received by the SBD node to when it is actually delivered to the Iridium constellation, and (2) There is a significant delay between the reception of each incoming message, so as to avoid cost overruns.

## SBD Air Node

The SBD Air Node forms the bridge between the air despatcher and the aircraft Rockblock modem. It performs scheduled mailbox checks to receive MT messages, and send MO messages.

### Sending MO messages

The SBD Air node subscribes to the **ogc/to_sbd** topic to receive messages from the air despatcher. These messages are handled in the callback function `sbd_get_mo_msg`. If the messages are accepted, they are placed in a local MO msg buffer `self._buffer` in preparation to be pushed out to the modem (and subsequently the Iridium constellation) during the next scheduled mailbox check.

>**Important**
>
> If the local MO msg buffer already has a message of higher priority than the incoming msg, then the incoming msg will be dropped. Otherwise, the incoming msg will overwrite the existing msg in the buffer. The priority levels of each msg type are stored in `self._msg_priority`

After the message is successfully written to the local MO buffer, it will be pushed to the Rockblock in the next scheduled mailbox check, which is handled by `sbd_check_mailbox`. After the mailbox check is complete, the function checks if any new messages have entered the local MO buffer. If no new messages were received, the local MO buffer is cleared

> **Note**
>
>If the mailbox check fails, the current SBD logic does not attempt to re-deliver the message, and will simply drop it. This is to prevent hogging of the local MO buffer
>
> Mailbox checks can fail for a variety of reasons, such as insufficient signal strength, congestion of resources at the satellite, or when there is inter-satellite handoff.

### Receiving MT messages/performing mailbox checks

Receiving MT messages are done during the scheduled mailbox checks. Unlike Telegram/SMS links, which have separate functions for sending and receiving messages, the SBD link performs both actions within the same function: `sbd_check_mailbox`. The function is called at regular intervals (regulated by the `self._interval` variable) by the rospy Timer.

> It is recommended to set this interval to anywhere between 5 - 10 minutes, so as to balance between reliability and cost of operating the link.

The way the function operates has already been described in the "Sending MO messages" category: The actual mailbox check is performed by calling the pyRockblock library. The pyRockblock library then calls the corresponding callback functions within the SBD Air Node depending on whether the mailbox check was successful. For example, if the mailbox check is successful, the `rockBlockRxReceived` function is called, which publishes any received MT message to the air despatcher.

The response from the satellite will also indicate if there are additional MT msgs waiting in the Iridium constellation. If so, further mailbox check sessions will be established to download these MT msgs until none are left.

## SBD Gnd Node

The SBD Gnd Node is the corresponding ground node that handles all communication on the SBD link. Unlike the SBD Air Node, which only communicates via an air Rockblock, the ground node communicates via both the Internet (server method) and the ground Rockblock (RB-2-RB method).

To communicate via RB-2-RB, the SBD Gnd Node interacts with the ground Rockblock the same way the air node interacts with the aircraft Rockblock, and inherits code from the air node for this purpose.

The difference between both nodes comes in when the server method is employed.

### Sending outgoing messages

The SBD Gnd node subscribes to the **ogc/to_sbd** topic to receive messages from the gnd despatcher. These messages are handled in the callback function `send_msg`

* The function first tries to send the message by doing a HTTP post to the Rock Seven server. The documentation on posting to the Rock Seven server can be found [here](https://docs.rockblock.rock7.com/reference#testinput).
* Should the above fail, the function falls back on the ground Rockblock, by calling the `sbd_get_mo_msg` function similar to how the sbd air node handles outgoing msgs

### Receiving incoming messages

This is handled by the `recv_msg` function.

If the RB-2-RB method is used, `recv_msg` will call `sbd_check_mailbox` to perform a mailbox check, with the rest of the steps being similar to the sbd air node.

If the server method is used, data is obtained from the Rock 7 server without going through the gnd Rockblock. In Yonah's application, the air Rockblock is configured to forward MO msgs via the Rock 7 server to Yonah's AWS EC2 Instance. The AWS Instance receives the data via HTTP Webhook (see the [Rock 7 docs](https://docs.rockblock.rock7.com/reference#receiving-mo-messages-via-http-webhook) on how to configure this) and stores them in a file called `/satcomms_server/buffer.txt`

> **Note**: The file in Yonah's AWS Instance has a buffer size of 1. It gets overwritten each time new data is received from the aircraft. Hence, the time interval between each request to the AWS Instance should be lower than the interval between mailbox checks of the air Rockblock

@TODO: Add diagram to explain flow of data from Rock 7 to AWS to Gnd

The SBD gnd node then pulls the data from the AWS server via an ssh connection. Any time the ssh connection gets broken, it prompts the node to switch to the RB-2-RB method. The switching logic will be elaborated in greater detail below.

## pyRockblock Library

The pyRockblock library does the heavy lifting of interfacing directly with the Rockblock modem. It was adopted and modified from Makersnake's [pyRockblock](https://github.com/MakerSnake/pyRockBlock) module. The module is located in the sbd package, under `scripts/rockBlock.py`

The scheduled mailbox checks are handled by `messageCheck`. It will first ensure that the connection status is ok, by querying the network time and checking the signal strength. Next, it pushes any pending MO messages from the local MO msg buffer to the Rockblock's MO buffer. Afterwards, it performs the mailbox check. Finally, it passes any MT msgs or error codes back to the SBD node via the callback functions.

As the mailbox check can sometimes fail, measures are taken to ensure higher probability of delivery. Makersnake's explanation of these measures in his [tutorial](http://makersnake.com/rockblock/) are more than sufficient, hence we will quote him here:

>"When you try to and send a message the library will first query the signal strength from the modem (AT+CSQ). The signal strength is expressed on a 0 to 5 scale, where 0 is no signal, and 5 is perfect signal – just like the signal bars on your mobile/cell phone.
>
>The signal strength is only updated every few seconds and is approximate, so even with a signal strength of 5 transmissions can still fail, conversely a signal strength of 1 can be acceptable for transmission. So really its just an approximate guide, that may, or may not be correct (insert pinch of salt here)!
>
>For the library, i’ll consider that a signal strength of 2 to be acceptable to attempt to establish a satellite session – if the signal strength is less than this, we’ll go to sleep for a bit and then retry, this will occur a maximum of 10 times before permanently failing.
>
>After verifying the signal strength, we’ll write the message to the modem’s output buffer (AT+SBDWB) and attempt then to initiate the satellite session (AT+SBDIX). If this fails, it often does, it will try again a maximum of 3 times automatically before permanently failing.
>
>It will typically take 20-30 seconds to establish a satellite connection, but given the various levels of retry, I would only start to panic if this process takes more than a couple of minutes!"

Note that in our adaptation of pyRockblock, the number of failed signal queries is reduced from 10 to 5.

In addition, the `messageCheck` function also checks for two things when transferring msgs from the local MO msg buffer to the Rockblock MO buffer: (1) Whether the msg is a regular payload, which is used to determine whether binary compression of the MO msgs is required; (2) Whether the server or RB-2-RB methods are used, which is used to determine whether a Rockblock prefix is required. The handlers for this checks will explained in greater detail below.

# Misc

## Handling the RB-2-RB Method

When messaging between Rockblocks, a prefix specifying the receipient's Rockblock serial number is required for every outgoing msg, as specified [in Rock 7's documentation](https://docs.rockblock.rock7.com/docs/messaging-between-rockblocks). This is required for the RB-2-RB method

Each time a mailbox check is performed, the sbd nodes inform the pyRockblock `messageCheck` function whether the prefix is required, and pass it the receipient's serial number. The pyRockblock module then does the actual work of attaching the prefix.

In addition, when a message is received either through pyRockblock or the SBD Gnd Node's server method (sometime, messages sent via the RB-2-RB method also end up in the server), it is first checked to see whether a Rockblock prefix is present. If so, the prefix is removed before being passed to the SBD and subsequently the despatcher nodes.

Finally, depending on whether a message is sent in binary or plaintext form, the prefix format will differ. This has implications when it comes to binary-compression of regular payload, which will be elaborated upon in the next section.

## Binary Compression of Regular Payload

Rock 7's services charge 1 credit for every 50 bytes of payload sent. To save cost, every message sent across the SBD link is kept to a maximum length of 50 bytes. This can be problematic for the regular payload, which can easily reach lengths of 50 - 60 characters in plaintext form. In order to satisfy the 50 byte limit, binary compression of the regular payload - inclusive of its message headers - is essential.

For the time being, regular payloads are the only message type in the OGC system which require binary compression.

Each time a mailbox check is performed, the sbd nodes inform the pyRockblock `messageCheck` function if the msg in the local MO buffer is a regular payload. If so, the function will perform binary compression of the message before pushing it to the Rockblock MO buffer.

> **Important**
>
>The entire message, including its headers, will be compressed. In particular, the Rockblock prefixes needs to adhere to a set of prerequisites (specified [here](https://docs.rockblock.rock7.com/docs/messaging-between-rockblocks)) in order for it to be recognized by Rock 7: **The serial number must take up 3 bytes, and compressed in big endian format.**

When receiving binary-compressed regular payloads - either through the pyRockblock or the SBD Gnd node server method - the code will detect whether the msg is a binary-compressed regular payload, before employing the required methods to uncompress it.

The framework for binary compression/uncompression of regular payload is based in the despatcher's regular.py module, found in the despatcher package's `scripts` folder. More information can be found on the Regular Payload documentation.

The python struct module is used to perform the binary compression/uncompression. A simple tutorial on how to pack the data for Rockblock's purposes can be found [here](https://learn.adafruit.com/using-the-rockblock-iridium-modem?view=all#packing-data-in-python-3059024-11).

## Switching between RB-2-RB and server methods

**_Note: This is a beta feature_**

The SBD Ground Node is configured to switch automatically between server and RB-2-RB methods, and inform the Air Node when such a switch takes place (currently, there is no way for the air node to automatically detect whether a switch is required)

The SBD Gnd Node communicates with our AWS server via an ssh connection. Any time the connection is broken - which usually occurs when cellular connection is intermittent - it triggers a switch to the RB-2-RB method, and the ground will send commands to all aircraft (via the RB-2-RB method) to switch accordingly. The logic for this can be found in the Gnd Node's `recv_msg` function.

However, informing all the aircraft to switch involves a delay, which increases with the number of aircraft. Suppose there are 5 aircraft talking to one GCS, with a mailbox check interval of 5 minutes. The time taken for the GCS to finish informing all aircraft to switch - assuming all mailbox checks are successful - is thus 25 minutes!

To overcome this delay, an intermediate **switch state** is introduced; in this state, the ground side has switched to the RB-2-RB method, but is still in the process of informing all aircraft to switch. In this switch state, the usual timer controlling the interval between mailbox checks is paused, with the switch state carrying out mailbox checks as quickly as possible to send the switch commands to all aircraft. After this is done, the ground side exits the switch state and resumes the timer.

@TODO: Insert state machine diagram

While in the RB-2-RB state, the SBD gnd node will continually attempt to re-establish the ssh connection to the server (within the `recv_msg` function). If the connection is successfully re-established, the process is the reverse of the above; the ground node will enter the switch state to inform all aircraft to switch back to the server method.

The commands used in the switch state are:

* "sbd switch 0": Switch to the RB-2-RB method
* "sbd switch 1": Switch to the server method

# Resources

* [Rockblock Official Documentation](https://docs.rockblock.rock7.com/docs)
* [Makersnake's pyRockblock Tutorial](http://makersnake.com/rockblock/)