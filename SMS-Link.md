# Introduction

This is the link which communicates over Short Message Service (SMS). 

The SMS-link makes use of the globally available cellular network to send data between our airplanes ground control. It serves as a slower but reliable backup to the Telegram link for the event where the area served does not have 3G/4G network coverage. 

# Overview

The SMS link uses the gsmctl commands available to the Teltonika RUTXXX Routers (Specifically the RUT955) to send and receive data between the plane and the ground control. 

1. **`gsmctl -S -r 1`**

    This reads the first message stored in the memory. 

2. **`gsmctl -S -d 1`**

    This deletes the first message in the stored memory. We use this iteratively on startup to clear the previous messages in order to start from a clean slate when the aircraft is rebooted. 

3. **`gsmctl -S -s "<NUMBER> <MESSAGE>`"**

    This is the command used to send messages using the router. The message is sent and received as a string, and shortened by our own methods. 

# Code architecture

## Sending a message

In order to send a message, we shorten it as much as possible (see Despatcher) before sending it using the command as described above. 

## Receiving a message

Receiving messages is also simple, the read message command is run at a set interval `self.interval` (default = 0.5s) using `rospy.Timer()` and the contents of the message is read. 

Messages from unknown numbers will be rejected so as to increase the security of our communication. (See Identifiers)

Messages are immediately deleted after being read to reduce the memory used as well as not to interfere with future messages. This is because new messages are appended to the message list, and not prepended to the start of the list. 

# Misc

The gsmctl commands used in SMS-link are currently saved in RuTOS.py as a library as these commands are used in other packages as well. 