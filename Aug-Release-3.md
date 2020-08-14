# Yonah Ops Ground Control (OGC) beta showcase: Part 3

# Behind the scenes: OGC's back-end packages

In our earlier posts, we talked about our triple-redundant link system, as well as the front-end user interface. In our final post, we will share about the rest of the system - namely, the back-end packages that perform hidden, but equally important tasks in the Ops Ground Control

![OGC Architecture](images/ogc/development/ogc_dev_architecture.png)
_The red and blue portions are our main focus of today_

The back-end work is handled by the following packages:

* **Despatchers**: The central units of the OGC
* **Identifiers**: The gatekeepers to our database of authorized devices
* **Mission Handlers (e.g. Rff)**: Handle autonomous waypoint flights (e.g. loading of new waypoint files after each flight)
* **Statustext Handlers**: Filter, encode and decode selected Ardupilot statustext messages

## Despatchers

These are the central units where all data must pass through. They serve as the bridge between the endpoints (MAVROS and RQT) and the links. Such a design also allowed us to abstract any message handling logic (e.g. compilation and compression of messages) away from the links, so that the code did not become overdependent on any one link.

The full inner-workings of the despatcher package have been detailed in our [documentation](https://github.com/yonahbox/Yonah_ROS_packages/wiki/Despatchers). For today, we share some learnings from the design of the despatcher packages.

### The importance of modularization

Anyone who is familiar with basic programming will understand the importance of ensuring readable code. This is more so in a software engineering project. What if someone wanted to add a new ground-to-air command? Or a new entry in our regular payload? As our despatcher code expanded to accomodate more features, we had to take these into account; hence the presence of modules such as "G2A" and "Regular Payload", consolidating common topics and making future development more streamlined.

### Security vs Convenience

This has always been an age-old debate: The more secure you want the system to be, the more you need to sacrifice elements of convenience. We found this out after taking great pains to ensure that our despatchers could filter out any rogue messages, e.g.

1. Ensuring that unauthorized devices could not send commands to our drones (see the Identifiers section below for more details)
2. Rejecting messages that are deemed "too old" - the last thing we wanted was our drone powering up and receiving an "arm" command that was transmitted several days ago

But in the process of adding these restrictions, it also made our testing much less convenient, for we had to ensure that every test message adhered to the requirements that the despatcher nodes laid down.

## Identifiers

## Mission Handling

## Statustext Handling

# Moving Forward