# Getting Started

This section contains the setup instructions for Yonah's ROS Packages

# System Compatibility

As of August 2020, all of Yonah's ROS Packages haved been tested to work on the following OS and distros:

* Ubuntu 16.04, ROS Kinetic
* Ubuntu 20.04, ROS Noetic

It is strongly encouraged to use Ubuntu 20.04, as 16.04 will be reaching end-of-life soon (April 2021)

All our ROS packages are written in Python 3. However, they are also compatible with Python 2 elements within ROS Kinetic.

# Workspaces and Packages

@TODO: Combine air_data and air_sms into a single workspace

| Workspace | Package(s) | Description |
|-----------|------------|-------------|
| bonedata_ws | air_data | Cellular Data Telemetry link for Technical Development |
| bonesms_ws | air_sms | SMS Telemetry link for Technical Development |
| ogc_ws | See [OGC Development Page](Development#package-breakdown) | Ops Ground Control (OGC) - Custom communication system for operational usage |