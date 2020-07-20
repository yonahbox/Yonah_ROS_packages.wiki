# Introduction

The Ops Ground Control (OGC) is Yonah's custom ground control station to be used in operations.

Note that this is different from the ground control that is used for technical development (MAVProxy)

# Background

Existing GCSes such as MAVProxy and Mission Planner provide low-latency, high-fidelity control over MAVlink. This has served Yonah well in technical development (see the Data Tech workspace for more details)

However, they have their drawbacks when it comes to actual operations:

* **Clunky**: The proliferation of MAVlink data can be overwhelming to a new user. This is not helpful in operations where efficiency is key. At the end of the day, the ground operator only needs a few key information and commands to do their job
* **Multi-aircraft handling**: Most existing GCS do not have the ability to monitor and control multiple UAVs from a single terminal
* **Difficult to operate in Yonah's operations context**: Yonah's ops require the GCS to provide reliable, long-range communication in rural environments, where cellular data may not always be available

The OGC serves to tackle the problems stated above.

# Contributors

**Lau Yan Han:**
* SMS Telemetry
* SBD (Satellite) Telemetry
* Message Headers

**Petrus Kanisius Dani**
* RQT User Interface
* Regular Payload

**Rumesh Sudhaharan**
* Telegram (Cellular Data) Telemetry
* Identifiers

**Wang HuaChen**
* Mission Handling
* Statustext Handling
* SMS Telemetry