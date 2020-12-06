# Introduction

The Ops Ground Control (OGC) is Yonah's custom ground control station (GCS) to be used in operations.

Note that this is different from the ground control that is used for technical development (MAVProxy)

# Background

Existing GCS such as MAVProxy and Mission Planner provide low-latency, high-fidelity control over MAVlink. This has served Yonah well in technical development (see the Data Tech workspace for more details)

![MAVProxy](images/ogc/overview/mavproxy_linux.jpg)

_MAVProxy on Ubuntu. Image from [MAVProxy documentation](https://ardupilot.github.io/MAVProxy/html/index.html)_

However, they have their drawbacks when it comes to actual operations: The proliferation of MAVlink data can be clunky and overwhelming, and existing solutions are not suited for multi-aircraft, rural operations.

Yonah's OGC serves to value add on the following:

* **User-friendly**: At the end of the day, the ground controllers only need certain key information and commands to do their job; acccess to all MAVlink data is not essential. A efficient, user-friendly interface is more important.
* **Multi-aircraft handling**: Provide the ability to monitor and control several aircraft from a single GCS
* **Flexible, long-range comms**: Provide reliable, long-range communication that can adapt to in rural environments; for example, being able to work with and without cellular coverage

![NEMO-UAV](images/ogc/overview/nemo.JPG)

# Contributors

**Lau Yan Han:**
* SMS Telemetry
* SBD (Satellite) Telemetry
* Message Headers
* Link Switching (Baseline)

**Dani Purwadi**
* RQT User Interface
* Regular Payload
* Feedback Message Design

**Rumesh Sudhaharan**
* Telegram (Cellular Data) Telemetry
* Identifiers
* File Syncing

**Wang Huachen**
* Mission Handling (including Return-From-Flight Ops)
* Statustext Handling
* SMS Telemetry
* Link Switching (Optimization)