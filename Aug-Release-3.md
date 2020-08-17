# Yonah Ops Ground Control (OGC) beta showcase: Part 3

In our earlier posts, we talked about our triple-redundant link system, as well as the front-end user interface. In our final post, we will share about the rest of the system - namely, the back-end packages that perform hidden, but equally important tasks in the Ops Ground Control

# Behind the scenes: OGC's back-end packages

![OGC Architecture](images/ogc/development/ogc_dev_architecture.png)
_The red and blue portions are our main focus of today_

The back-end work is handled by the following packages:

* **Despatchers**: The central units of the OGC
* **Identifiers**: The gatekeepers to our database of authorized devices
* **Mission Handlers (e.g. Rff)**: Handle autonomous waypoint flights (e.g. loading of new waypoint files after each flight)
* **Statustext Handlers**: Filter, encode and decode selected Ardupilot statustext messages

## Despatchers

The despatchers are the central units where all data must pass through. They are the bridge between the endpoints (MAVROS and RQT) and the links. Such a design allowed us to abstract any message handling logic (e.g. compilation and compression of messages) away from the links, so that the code did not become overdependent on any one link.

The full inner-workings of the despatcher package have been detailed in our [documentation](https://github.com/yonahbox/Yonah_ROS_packages/wiki/Despatchers). For today, we share some learnings from the design of the despatcher packages.

### The importance of modularization

Anyone who is familiar with basic programming will understand the importance of ensuring readable code. This is more so in a software engineering project. What if someone wanted to add a new ground-to-air command? Or a new entry in our regular payload? As our despatcher code expanded to accommodate more features, we had to take these into account; hence the presence of modules such as "G2A" and "Regular Payload", consolidating common topics and making future development more streamlined.

### Security vs Convenience

This is an age-old dilemma: The more secure you want the system to be, the more you need to sacrifice elements of convenience. We found this out after taking great pains to ensure that our despatchers could filter out any rogue messages, e.g.

1. Ensuring that unauthorized devices could not send commands to our drones (see the Identifiers section below for more details)
2. Rejecting messages that are deemed "too old" - the last thing we wanted was our drone powering up and receiving an "arm" command that was transmitted several days ago

But in the process of adding these restrictions, it also made our testing much less convenient, for we had to ensure that every test message adhered to the requirements that the despatcher nodes laid down.

## Identifiers

This package is integral for all our communication links. During the early stages of the OGC, we had to specify the phone number for each device we were testing with. As we moved onto multiple aircraft control, this proved tedious. We also had to provide more than just the phone number; for example, the SBD link would require the Rockblock serial and IMEI numbers. All these data had to be manually input to the system. This was a potential source of error during actual ops: What if an operator input the wrong info or forgot to change the information for all the links? For these reasons, we decided to come up a simpler, consolidated addressing system.

### The addressing system

The system we came up with used 2 numbers: A device type to indicate whether the device was an aircraft or a GCS, and a system ID which would uniquely identify each device. This information had to be appended to every message so that we could always identify the source of the message. We needed the addresses to be small as some of our links (especially SBD) had small length limits for each message.

![message headers](https://raw.githubusercontent.com/wiki/yonahbox/Yonah_ROS_packages/images/ogc/development/despatchers/message-headers/message-headers.png)

Now the operator just has to enter a single number for each device to communicate with.

The full breakdown of each message header is documented [here](https://github.com/yonahbox/Yonah_ROS_packages/wiki/Message-Headers).

### The address book

Now we had a way to uniquely identify all our systems, but also needed a way to know how to contact each of these devices. Each identifier should have some associated information with it. The solution to this is the Identifiers package, which is fully documented over [here](https://github.com/yonahbox/Yonah_ROS_packages/wiki/Identifiers).

We decided to store all the information in a JSON file. In this file, each identifier would have the associated phone number, SBD IMEI and serial numbers stored. This also gave us the opportunity to store other device specific information if needed.

### Initial work and improvements

The identifiers was initially implemented as a class, with each link had having its own instance of the class running at all times. This was inefficient and limiting; if the identifiers file was modified, each link had to refresh its copy of the identifier. Any new package would also need to have its own instance of the identifiers class running. This had the problem of having to specify the identifiers to each link we intended to launch. This was again a possible source of human error.

To fix this, the identifiers class was broken into its own package, with its data accessible by custom ROS services. With these changes, we only needed one instance of the identifiers class running at any time; the different services made would provide all the information any link would need. This made it possible to implement new services to edit the file itself, so operators could use our GUI to edit the identifiers file and without any need to access the raw JSON format unless something had gone wrong.

Now that we could write to the identifiers file directly, it became a lot easier to store any other information we would need. As mentioned in Part 1 of this series, the telegram link was greatly simplified and a lot unnecessary work was removed.

You might be wondering what was the point of editing the file if it would only stay on the device and not be shared with the other devices. This was a major concern for us right from the start and led us to work on syncing our files such that all our devices would have the latest version at all times. Although we do have a "working" version of the file syncing system, it is still a work in progress and so will not be included in this series of posts.

## Mission Handling

Mission handling does not exist as a package by itself and is instead integrated into the other nodes. This was born as a result of not having a way to autonomously continue onto the next location after a landing; a limitation of the ArduPilot code. Such behaviour was critical to Yonah's operations, where a single drone might be tasked to deliver to several villages within a single round trip. After the aircraft had landed at one delivery point and released its payload, how would it continue autonomously to the next delivery location?

Our implementation is explained [here](https://github.com/yonahbox/Yonah_ROS_packages/wiki/Mission-Handling), but in short, we used the following two definitions:

1. **Waypoint file** File which contained the waypoints of a particular flight. Similar to the waypoint files that Mission Planner/MAVProxy users are familiar with
2. **Mission file**: File which contains the list of waypoint files to be executed consecutively.

To keep it simple, mission and waypoint files were kept human-readable and stored as text format, but this may change as we start integrating waypoint and mission functions into the GUI for easier visualisation and editing (think of the map and mission editor module in MAVProxy!)

### RFF

After the mission handling logic was thought through, the question of how to safely take off again after a delivery was genesised. It was not possible to have trained operators at each receiving site, which would make it dangerous for the plane to arm itself without first making sure that the payload has been removed and the area is cleared for takeoff. We settled on integrating a button which the personnel receiving the payload could easily press. Once pressed, a system of lights and buzzers (inspired by CUAV's button, LED and buzzer system used in the [2018 outback challenge](http://canberrauav.org.au/outback-challenge-2018-debrief/)) would warn people near the plane to stay clear and prepare for takeoff. 

This button, LED and buzzer system was compiled into a RFF ("Return-from-flight") package, with the documentation [here](https://github.com/yonahbox/Yonah_ROS_packages/wiki/RFF). The RFF button uses one of the mission handling commands to upload the next waypoint file, while adding its own arm command and delay to provide sufficient time for people to clear the area. 

## Statustext Handling

In Yonah's operations, where the plane may be travelling long distances to deliver a payload, it is crucial to have information on the status of the aircraft at all times. While ArduPilot does have a statustext information stream where almost all information on the aircraft is published (these are the texts which appear in Mission Planner's "Messages" screen and MAVProxy's console), there are some which are not important to us. It is good to filter selected statustexts so that they do not clutter our GUI and save cost on sending them. As such, we found the need to apply filtering to the statustexts coming from MAVROS to better suit our needs. Sending them as a text string would also cost a large sum of money if a character-limited link was used (e.g. SMS, SBD); thus there was also a need to convert them to unique but short codes that could be easily decoded. 

Since the statustexts were hardcoded into the ArduPilot code, it was easy enough to figure out exactly how the statustexts will be phrased and map it to a code. This is then sent over one of our three links to the Ground Control Station and decoded using the same mapping system to convert it back to a human-readable string for display on the GUI. The limitation of such a system is that the node will need to be edited as development continues and the statustexts that we need change over time.

# Moving Forward

While most of our backend code has been tested to our satisfaction, there are several areas that require further development.

The first is the design of the file syncing system, as mentioned earlier. Being able to sync files smoothly across all devices would provide us with a lot of potential; for example, we could also use it to sync waypoint/mission files between the aircraft and GCS prior to a delivery mission.

Next, while we have a working RFF package, we noted the [safety issues](http://canberrauav.org.au/outback-challenge-2018-debrief/) which CUAV faced during the Outback challenge. In particular, the following statement caught our attention:

>"Most importantly we will ensure that in future designs all safety-critical actions (including warning LEDs and warning sounds) are controlled fully by the autopilot itself and not by the companion computer."

Looking back, our RFF package had the buzzer, LED and button **all** controlled by the companion computer! Definitely something we should move away from in the future. While we look forward to changes being made to Ardupilot to support such safety features, we as a team are not ready to modify and contribute to the Ardupilot code yet.

Third, our identifiers node made it easier for us to implement multiple aircraft handling (i.e. multiple aircraft communicating with one GCS). This was a key requirement of Yonah's OGC as mentioned in Part 1. But _what about multiple GCS_? In the scenario that an aircraft was talking to two ground terminals - a likely situation, considering that one GCS may fail - how would it know which GCS to send data to? That is something that is also on our to-do list.

# Conclusion

This wraps up our coverage of Yonah's Ops Ground Control, beta release. As mentioned in our very first post, the OGC aimed to provide the following:

1. **User-friendly operation**
2. **Multi-aircraft handling**
3. **Flexible, long-range communication**

Over the past 3 months of development, our team has learned a lot from this experience, and received a lot of help from the open-source community. Thus, we share our [code](https://github.com/yonahbox/Yonah_ROS_packages), [documentation](https://github.com/yonahbox/Yonah_ROS_packages/wiki), and insights here, in the hope that it may one day benefit someone out there who is working on similar projects.

![Yonah](images/flight-test.jpg)

Our list of contributors can be found [here](https://github.com/yonahbox/Yonah_ROS_packages/wiki/Ops-Ground-Control-(OGC)#contributors)

Signing out,

(insert usernames)

Yonah