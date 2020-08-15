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

This package is integral for all our communication links. During the early stages of the OGC, we had to specify the phone number for each device we were testing with. As we moved onto multiple aircraft control this proved tedious. We also knew we would have to provide the required details for each link. We knew this was also a potential source of error during the actual ops. What if an operator inputed the wrong info or forgot to change the information for all the links. For these reasons, we decided to come up with our own addressing system to make it simpler and easier to configure.

### The addressing system

The system we came up with was to use 2 numbers, a device type to indicate whether the device was an aircraft or a GCS and a system ID which would uniquely identify each device of a certain type. This information had to be put on every message as part of the message headers so that we could always identify the source of the message. We needed the addresses to be small as some of our links (especially SBD) had rather small character limits.

![message headers](https://raw.githubusercontent.com/wiki/yonahbox/Yonah_ROS_packages/images/ogc/development/despatchers/message-headers/message-headers.png)

Now the operator just has to enter a single number for each device to communicate with.

### The address book

Now we had a way to uniquely identify all our systems, but we also needed a way to know how to contact each of these devices. Each identifier should have some associated information with it. We decided to store all the information in a JSON file, the address book. In this file, each identifier would have the associated phone number, SBD IMEI and serial numbers stored. This also gave us the opportunity to store other device specific information if needed.

### Initial work and improvements

The identifiers work was initially done in a class and each link had to have its own instance of the class running at all times. This was inefficient and limiting as if the identifiers file changes, each link had to refresh its copy of the identifer. Any new package (like rqt) would also need to have its own instance of the identifiers class running. This had the problem of having to specify the identifiers to each link we intended to launch. This was again a possible source of human error

To fix this, we decided to break out identifiers into its own package and create new services to interact with the identifers information instead. With these changes, we only had one instance of the identifiers class running at any time. The different services made would provide all the information any link would need. Now that we only had one instance with access to the file itself, it was possible to implement new services to edit the file itself, so operators could use our GUI to edit the identifiers file and they would not need to see the JSON unless something had gone wrong.

Now that we could write to the identifiers file directly, it became a lot easier to store any other information we would need. As mentioned in part 1 of this series, the telegram link was greatly simplified and a lot unnecessary work was removed.

You might be wondering what is the point of editing the file if it would only stay on the device and not be shared with the other devices. This was major concern for us right from the start and led to work on syncing our files to all our devices so all of them would have the latest version at all times. Although we do have a "working" version of this file syncing, it is still a work in progress so will not be included in this series of posts.

## Mission Handling

## Statustext Handling

# Moving Forward