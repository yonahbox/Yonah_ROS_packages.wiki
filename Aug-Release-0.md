# Yonah Ops Ground Control (OGC) beta showcase: Part 0

>**Note**
>
>This page is a placeholder for drafting our August 2020 release. It will be deleted after the release

# Part 0: Introduction

Yonah - a social enterprise dedicated to delivering peace and comfort to underdeveloped communities, through the use of autonomous drone technology. Last year, we successfully test flew our Nemo cargo drone, with our findings shared [here](https://discuss.ardupilot.org/t/yonahs-nemo-quadplane-finally-autonomous/46461).

With an aircraft designed to ferry 3kg of payload over 100km, the next step was to ensure that we could maintain reliable communication with the drone over that range. Not surprisingly, conventional P2P radios such as the RfD900 wouldn't cut it. Instead, we employed a cellular data solution: Forwarding MAVlink telemetry via a web server to our ground control station running MAVProxy.

For the purposes of a flight test, this was good enough. It gave us low-latency, high fidelity data to monitor our drones in real-time, and our engineers had no issues navigating through the terminal-heavy environment of MAVProxy.

But in an operational context, 

# Architecture

(picture)

(brief description)

# Insights

Here are some takeaways that we had at the architectural level (more detailed insights will be talked about in subsequent releases)

* Making something that works is the simple part. Making it simple to work is the difficult part.
* MAVROS is a robust and effective system, but it does not give us all that we know
* Syncing files across ground and air is challenging - we will elaborate in Episode 3
* Dissimilar redundancy is not a well-researched area

# Moving foward

* Intelligent Link-Switching
* File syncing - still in beta phase!