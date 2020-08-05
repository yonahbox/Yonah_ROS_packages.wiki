# Introduction

The despatcher forms the bridge between the three links and MAVROS (for air) or RQT (for ground)

# Overview

The despatcher package contains the air and ground despatcher nodes. A simplified diagram of the centralised role which they play is shown below:

![despatcher](images/ogc/development/despatchers/despatcher.png)

The air despatcher extracts data from the Autopilot/MAVROS topics and compresses them into messages to be sent out via the three links. It also interprets incoming data from the links, and calls the required MAVROS services to issue commands to the aircraft. The ground despatcher performs similar actions, with the RQT GUI replacing MAVROS.

# Code Architecture

## Air Despatcher

### Handling A2G Messages

The Air Despatcher subcribes to a series of [MAVROS](http://wiki.ros.org/mavros) topics to obtain selected data. These data are interpreted and compiled into their respective messages via the respective callback functions - some of which are included in the regular.py module.

Regular payloads are handled by the `send_regular_payload` function, which compiles the regular payload before publishing it to one of the three link nodes. Which link node to publish to is determined by the `self.link_select` variable, which is passed to the despatcher as a ROS param.

>Currently, there is no way to dynamically change the "active" link during runtime, This is on the @TODO list

Non-regular payloads - also known as "on-demand" messages, are handled in a variety of ways:

* Statustext messages are handled by `get_status_text`, which subscribes to the topic published by the statustext handler node
* Special alerts are handled by `check_alerts`
* Acknowledgment messages are handled by `_send_ack`

Before publishing to the link nodes, all message first have their headers attached to them (see [Message Headers](/Message-Headers.md) documentation). The messsage is then published together with the ID number of the ground receipient, in the form of a LinkMessage.

### Handling G2A messages

G2A messages are handled by `check_incoming_msgs`. The function first checks if the message is new, and rejects any "old" msgs. It then strips the headers, parses the message, and calls the respective G2A handler function depending on the nature of the command.

These G2A handler functions are located in the despatcher package's G2A module. The functions call the neccesary MAVROS services to forward commands to the autopilot.

## Ground Despatcher

# Misc

## Regular Payload Module

## G2A Module

## Mission Handling Modules

# Resources