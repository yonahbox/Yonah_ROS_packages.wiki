# Introduction

This is the developer docs for Yonah's Ops Ground Control. Its aim is to break down the architecture of the OGC code in a simple manner, so that a new developer who wishes to improve the system will find it easier to get started.

# Overview

The Ops Ground Control is designed around the ROS framework in a Linux environment. It interfaces with MAVlink based autopilots through the MAVROS node

![OGC Architecture](images/ogc/development/ogc_dev_architecture.png)

* **Link**: Nodes handling the three main communication links (Telegram, SMS, SBD)
* **Despatcher**: Centralized nodes to consolidate and forward messages between the links and other nodes
* **Endpoints**: Endpoints of the ROS system. On the aircraft, this is MAVROS, which interfaces directly with the autopilot. On the ground, this is RQT, which interfaces directly with the ground operator
* **Misc**: Other nodes that perform miscellaneous (but equally important) functions

While most packages have two separate environments - one for the aircraft and one for the ground - some packages contain nodes that can run symmetrically on both air and ground (e.g. telegram link)

The nodes and their communication on the **ground side** can be easily visualised using the RQT Graphing tool:

![OGC Rosgraph](images/ogc/development/ogc_rosgraph.png)
# Package Breakdown

| Package   | Node(s)        | Category   | Description						    |
|-----------|----------------|------------|-------------------------------------|
| despatcher | air_despatcher<br>gnd_despatcher<br>switcher<br>timeout | despatcher | Consolidates message handling on air side<br>Consolidates message handling on ground side<br>Handles intelligent link switching<br>Handles G2A timeout tracking for feedback message system |
| file_sync | syncthing_node | misc | Syncing of files between air and ground. Symmetrical on both air and ground |
| identifiers| identifiers_server | misc | Provisioning of key device identifiers for a given device. Symmetrical on both air and ground |
| rff | rff | misc | Monitoring and activation of return-from-flight button on aircraft |
| sbd | sbd_air_link<br>sbd_gnd_link | link | Handles SBD Link on the air side<br>Handles SBD Link on the ground side |
| sms | sms_link       | link      | Handles SMS Link. Symmetrical on both air and ground |
| statustext | air_statustext<br>gnd_statustext | misc | Statustext Handling for air side<br>Statustext Handling for ground side |
| telegram | telegram_link | link | Handles Telegram Cellular Data Link. Symmetrical on both air and ground |
| yonah_rqt | yonah_rqt | endpoints | RQT Graphical User Interface for ground operators |