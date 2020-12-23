# Introduction

The despatcher forms the bridge between the three links and MAVROS (for air) or RQT (for ground)

# Overview

The despatcher package contains the air and ground despatcher nodes. A simplified diagram of the centralised role which they play is shown below, with the despatchers highlighted in red:

![despatcher](images/ogc/development/despatchers/despatcher.png)

# Code Architecture

## Air Despatcher

The air despatcher extracts data from MAVROS topics and compresses them into messages to be sent out via the three links. It also interprets incoming data from the links, and calls the required MAVROS services to issue commands to the aircraft.

### Handling A2G Messages

The Air Despatcher subcribes to a series of [MAVROS](http://wiki.ros.org/mavros) topics to obtain selected data. These data are interpreted and compiled into their respective messages via the respective callback functions - some of which are included in the regular.py module.

Regular payloads are handled by the `send_regular_payload` function, which compiles the regular payload before publishing it to one of the three link nodes. Which link node to publish to is determined by the `self.link_select` variable, which changes dynamically during runtime based on the conditions of the links as determined by the [switcher](LinkSwitch).

Non-regular payloads - also known as "on-demand" messages, are handled in a variety of ways:

* Statustext messages are handled by `get_status_text`, which subscribes to the topic published by the statustext handler node
* Special alerts are handled by `check_alerts`
* Acknowledgment messages are handled by `_send_ack`

Before publishing to the link nodes, all message first have their headers attached to them (see [Message Headers](Message-Headers) documentation). The message is then published together with the ID number of the ground recipient, in the form of a LinkMessage.

### Handling G2A messages

G2A messages are handled by `check_incoming_msgs`. The function first checks if the message is new, and rejects any "old" messages. It then strips the headers, parses the message, and calls the respective G2A handler function depending on the nature of the command.

These G2A handler functions are located in the despatcher package's G2A module. The functions call the necessary MAVROS services to forward commands to the autopilot.

## Ground Despatcher

The ground despatcher interprets incoming data from the links, and publishes them to the downstream interfaces (e.g. RQT, Statustext Handler). It also receives commands from the RQT GUI, prepares them and sends them out on the three links.

### Handling A2G messages

A2G messages are handled by `check_incoming_msgs`. The function first checks if the message is new, and rejects any "old" messages. It then strips the headers, parses the message, and publishes it to either the RQT or Statustest Handler depending on the message type:

* If the message is a regular payload, it is published to the RQT's regular payload topic
* If the message is an encoded statustext, it is published to the statustext handler for decoding
* If the message is a mission update message, it will trigger the sequence of events for [mission file syncing](Sync-Telegram)
* All other messages are published to the RQT's on-demand topic

### Handling G2A messages

G2A commands are handled by `handle_outgoing_msgs`.

* If the command is invalid, it will publish an "Invalid Message" error to RQT
* Otherwise, the required headers will be added to the command, and published to one of the three links (depending on the status of `self._link_select`)
* It will then notify RQT that the command has been published to the links (see [Feedback Message System](Feedback) for more information)

# Misc

## Interaction with other nodes

Apart from the interaction with MAVROS, RQT and the three links as described above, the despatcher node also interacts with the following nodes:

**RFF**: When receiving mission/wp commands, the air despatcher will publish feedback messages accordingly to the RFF node via the `ogc/to_rff` topic. The handler functions for these actions are in the G2A module. Any triggers by the RFF node (e.g. pressing the button) will also relay mission commands to the air despatcher via the `ogc/from_rff` topic. See the [RFF documentation](RFF) for more details.

**Statustext Handler**: The air despatcher receives encoded statustext messages from the air statustext node before forwarding them to the links. Correspondingly, the ground despatcher receives the same statustext messages from the three links, and forwards them to the ground statustext node for decoding. See the [Statustext documentation](Statustext) for more details.

## Despatcher Modules

Despatcher uses the following modules, which are located in the `scripts` folder of the despatcher package:

**G2A**: Consolidates all G2A commands. File name: `g2a.py`. @TODO: Add instructions on how to add a new G2A command

**Regular Payload**: Consolidates all handling of regular payload. File name: `regular.py`. See the [Regular Payload documentation](Regular-Payload-Design) for more details

**Waypoint**: Consolidates handling of MAVROS waypoint logic (e.g. pushing a waypoint file to MAVROS). File name: `waypoint.py`. See the [Mission Handling documentation](Mission-Handling) documentation for more details

**Mission Server _(deprecated)_**: Handles syncing of mission files via a centralized server. This has been deprecated in favour of other file syncing methods. 