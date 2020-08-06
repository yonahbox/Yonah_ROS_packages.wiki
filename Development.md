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

# Package Breakdown

| Package   | Node(s)        | Category   | Description						    |
|-----------|----------------|------------|-------------------------------------|
| telegram   | telegram_link  | link      | Handles Telegram Cellular Data Link. Symmetrical on both air and ground |
| sms        | sms_link       | link      | Handles SMS Link. Symmetrical on both air and ground |
| sbd        | sbd_air_node   | link      | Handles SBD Link on the air side |
| sbd        | sbd_gnd_node   | link      | Handles SBD Link on the ground side |
| despatcher | air_despatcher | despatcher| Consolidates message handling on air side |
| despatcher | gnd_despatcher | despatcher| Consolidates message handling on ground side |
| rqt_mypkg  | rqt_mypkg      | endpoints | RQT Graphical User Interface for ground operators |
| statustext | air_statustext | misc      | Statustext Handling for air side |
| statustext | gnd_statustext | misc      | Statustext Handling for ground side |
| rff        | rff            | misc      | Monitoring and activation of return-from-flight button on aircraft |
| identifiers| identifiers_server | misc      | Provisioning of key device identifiers for a given device. Symmetrical on both air and ground |
| identifiers| syncthing      | misc      | Syncing of files between air and ground (_beta_) |
