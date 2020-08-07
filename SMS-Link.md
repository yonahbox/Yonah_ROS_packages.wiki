# Introduction

This link communicates over the celluar network using SMS as its backend

Advantages of this link
* Low cost
* High existing global cellular coverage
* Low latency compared to SBD-Link

Disadvantages
* Limited to 160 characters (cost goes up for messages exceeding 160 characters)
* Message will be split if longer than 160 characters, affecting processing

# Overview

## Hardware

<img src="images/ogc/development/sms-link/rut955.png" width="500"/>

The [Teltonika RUT955 Router](https://teltonika-networks.com/product/rut955/) is used by Yonah for all our cellular communication needs. Each system (aircraft/ground control) requires it's own router and sim card. However the code should work with all Teltonika RUTXXX Routers and can also be adapted to other brands. 

## Commands

The SMS link uses the gsmctl commands available to the Teltonika RUTXXX Routers to send and receive data between the plane and the ground control. 

**Note:** If using different routers, make sure that the commands work on the routers used before starting the link

| Command	                            	| Description	|
| :---		                            	| :---			|
| `gsmctl -S -r <MSG NO>`		            |  This reads the selected message (MSG NO) stored in the router memory. The number starts at 1, with 1 being the oldest message. |
| `gsmctl -S -d <MSG NO>`		            |  This deletes the selected message (MSG NO) in the stored memory. The number starts at 1, with 1 being the oldest message. |
| `gsmctl -S -s "<NUMBER> <MESSAGE>"`		|  This is the command used to send messages using the router. The message is sent and received as a string. (the data is processed by the [despatcher node](Despatchers) before being sent to the links as strings) |

# Code architecture

The router commands can be found in `/scripts/RuTOS.py`, and additional commands can be added in based on the router you are using. 

## Sending a message

The SMS-link uses the send message command `gsmctl -S -s "<NUMBER> <MESSAGE>"` to send messages in plaintext. The messages are fomatted by the [despatcher node](Despatchers) to pass on metadata such as sender, timestamp etc. 

## Receiving a message

Receiving messages is also simple, the read message command `gsmctl -S -r 1` is run at a set interval `self.interval` (default = 0.5s) to read the contents on the first message. This can be found in the init function in `sms_link.py`. 

The sender and timestamp are processed to increase the communication security. Messages from unknown numbers will be rejected by the link and messages which are old (the previous message has a later timestamp) will be rejected by the despatcher. 

Messages are immediately deleted after being read to reduce the memory used as well as not to interfere with future messages. The storage is also purged at node startup, allowing us to always read the 1st message and not need to worry when the message storage is full. 