# Introduction

This is the link which communicates over Short Message Service (SMS). 

The SMS-link makes use of the globally available cellular network to send data between our airplanes ground control. It serves as a slower but reliable backup to the Telegram link for the event where the area served does not have 3G/4G network coverage. 

# Overview

## Hardware

The Teltonika RUT955 Router is used by Yonah for all our cellular communication needs. Each system (aircraft/ground control) requires it's own router and sim card. 

## Commands

The SMS link uses the gsmctl commands available to the Teltonika RUTXXX Routers to send and receive data between the plane and the ground control. 

**Note:** If using different routers, make sure that the commands work on the routers used before starting the link

1. **`gsmctl -S -r <MSG NO>`**

    This reads the selected message stored in the router memory. 

2. **`gsmctl -S -d <MSG NO>`**

    This deletes the selected message in the stored memory. 

3. **`gsmctl -S -s "<NUMBER> <MESSAGE>"`**

    This is the command used to send messages using the router. The message is sent and received as a string, and shortened by our own methods. 

# Code architecture

The router commands can be found in `/scripts/RuTOS.py`, and additional commands can be added in based on your router. 

## Sending a message

The SMS-link uses the send message command `gsmctl -S -s "<NUMBER> <MESSAGE>"` to send messages in plaintext. The messages are fomatted by the despatchers (@TODO: ADD LINK) to pass on metadata such as sender, timestamp etc. 

## Receiving a message

Receiving messages is also simple, the read message command `gsmctl -S -r 1` is run at a set interval `self.interval` (default = 0.5s) to read the contents on the first message. The sender and time information is processed and messages from unknown numbers will be rejected so as to increase the security of our communication. (See Identifiers)

Messages are immediately deleted after being read to reduce the memory used as well as not to interfere with future messages. This is because new messages are appended to the message list, and not prepended to the start of the list. 