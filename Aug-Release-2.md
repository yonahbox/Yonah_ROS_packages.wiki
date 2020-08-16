# Yonah Ops Ground Control (OGC) beta showcase: Part 2

## Background Context

Previously, Yonah has been using [MAVProxy](https://ardupilot.org/mavproxy/) as our GCS for flight-tests. MAVProxy is a great tool, but it has a steep learning curve, especially when introduced to a layman who has no technical background. For example, you would need to be familiar with the basic terminal commands and the Linux system to operate it. Since our end-goal is for the Yonah system to be operated by people who have nearly zero technical background, we decided to create a more user-friendly interface that allows the operator to send commands through buttons instead of command lines. Hence, the birth of this system

# The frontend interface

Since our system uses the Robot Operating System (ROS), we decided to use the rqt framework to help us build the frontend interface. rqt is a software framework of ROS that implements the various GUI tools in the form of plugins. It is based on the Qt framework and users can write a custom plugin using python or C++.

There are a few reasons why we chose to use rqt for our GUI:

1. It is based on ROS, which our system uses also
2. Qt framework it is based on has quite a large number of users, and also there are quite a few well-developed open-sourced rqt plugin available
3. It is written in python or C++ — languages that are familiar to our avionics team.

Rundown of rqt features

- Multi-aircraft support (only when using Yonah's triple redundancy link)
- Display important information in a user-friendly manner
- Ability to send commands (arm, disarm, change flight mode, load waypoint file) to aircraft
- Ability to change authorized ground and air units (using edit identifiers function)
- Opening ROS logs
- Load a pre-flight checklist

(insert picture of rqt)

# Details

To install rqt see procedure here 

Once you have rqt running and opened, you should see an interface that looks something like this

[//insert](//insert) picture

The User-Interface (UI) is roughly segmented into 3 parts — the waypoint window, the command window and the summary / aircraft info window. The names are quite explanatory, but the waypoint window shows the current waypoint of the aircraft and the percentage completion of it. The command window is what is responsible for sending commands to the aircraft or other components. Lastly, the summary window contains a condensed information of each aircraft whereas the tabs next to it are the aircrafts info window which contains the detailed information for every aircraft.

As of now, the rqt is only configured to run with MAVProxy SITL or Yonah's link system. To link it with SITL, simply run rqt and launch the SITL and the MAVROS script. You should automatically see the Aircraft 1 field populated. Note with SITL rqt only supports single aircraft usage and without the functionality of the command window (this is because command window is set to send the information through the Yonah links, which is not used in the case of SITL usage). 

### Design Decision

There are a few design decisions that were made that leads to this configuration. The few key factors are

- It must be intuitive/easy to navigate through for users using the UI
- User can see the important information quickly (in case of emergency)
- Easy to see under less than ideal lighting conditions (such as under the sun)

Therefore, we decided to layout the rqt as such (see figure 1.1). Human eyes tend to look from left to right, top to bottom, hence we put the most important information on the top left, which is the waypoint information and percentage completion of the mission (remember our end target are employees who are tasked to just fly the drone without a deep technical background, hence to them knowing how much the aircraft has flown is more important than the airspeed or altitude of the aircraft). 

The next instinctive segment to look at is the summary window/aircraft info. We put a summary window because we want the user to be able to obtain the crucial information about the aircraft without even clicking once. However, should the user need to see more detailed information, he can still do so buy visiting the aircraft info window which is just one click away.

Lastly, all the command buttons are centralised at the bottom part of the rqt, where it won't distract the user's view angle so the user can focus on the top 2 important fields. The most important command buttons are located at the first row with the largest button size namely arming, disarming, and sending an aircraft, which allow the user to quickly identify these buttons should emergency cases arise

### Guarding against human mistakes

In a system, human mistakes are the most dangerous, and at the same time, preventable cause of an accident. Therefore, rqt as a frontend needs to have safeguards to protect the system against as many human mistakes as possible. This is done through several methods such as confirmation windows. 

A confirmation window will be triggered when the user makes certain important decisions or when the user skips certain steps. For example, ARM and DISARM buttons all have a confirmation window to prevent accidental clicks which can cause tragic accidents to happen. This confirmation window is also present when the user tries to ARM the aircraft before performing a pre-flight checklist. 

Another preventive measure that exists in rqt against human mistakes is the syncing of the aircraft info tab and the command window drop-down menu tab (see figure). When the user selects an aircraft info tab, the command window drop-down menu will automatically change to follow the aircraft info tab. This is to prevent user sending a command to the wrong aircraft. 

[//insert](//insert) picture
## Insights

(Add in our insights as bullet points)

## Moving forward

(Add in our insights as bullet points)