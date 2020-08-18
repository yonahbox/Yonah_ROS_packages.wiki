# Yonah Ops Ground Control (OGC) beta showcase: Part 2

In our earlier post, we talked about our triple-redundant communication system. Today, we shift our focus to the ground operator's user interface - the RQT GUI.

As mentioned earlier, Yonah used [MAVProxy](https://ardupilot.org/mavproxy/) as our GCS for flight-tests. MAVProxy is a great tool, but it has a steep learning curve, especially when introduced to a layman who has no technical background. For example, you would need to be familiar with the basic Linux terminal commands to operate it. Since our end-goal is for our drone delivery system to be operated by users with little technical background, we had to create a more user-friendly interface that allows the operator to interact with the aircraft through buttons instead of command line; hence the birth of this project.

# The frontend interface

Since our system uses the [Robot Operating System (ROS)](http://wiki.ros.org/), we decided to use the rqt to help us build the frontend interface. [rqt](http://wiki.ros.org/rqt) is a software framework of ROS that implements the various GUI tools in the form of plugins. It is based on the [Qt framework](https://wiki.qt.io/About_Qt) and users can write a custom plugin using python or C++.

There are a few reasons why we chose to use rqt for our GUI:

1. It is based on ROS, which our system uses also
2. The Qt framework has quite a large number of users, and also there are quite a few well-developed open-sourced rqt plugin available
3. It is written in python or C++ — languages that are familiar to our avionics team.

![rqtmainpage.png](images/ogc/development/rqt/rqtmainpage.png)

# Details

To install Yonah's rqt, see procedure [on our wiki page](https://github.com/yonahbox/Yonah_ROS_packages/wiki/Required-Software) 

A full documentation on Yonah's rqt is also included in our [wiki](https://github.com/yonahbox/Yonah_ROS_packages/wiki/OGC-RQt); here, we only share the crucial details and some insights.

Once you have rqt running and opened, you should see an interface that looks something like the previous figure

![rqtalpharelease.png](images/ogc/development/rqt/rqtmainpageannotated.png)

The User-Interface (UI) is segmented into 3 parts — waypoint window, command window and summary/aircraft info window. The names are quite explanatory -- the waypoint window shows the current waypoint of the aircraft and the percentage completion of a mission. The command window is responsible for sending commands to the aircraft. The summary window contains condensed information of each aircraft whereas the tabs next to it are the aircraft info window, which contains the detailed information for every aircraft.

While the rqt is designed to work with Yonah's triple-redundant link system, it can also be connected directly to MAVROS + SITL running on the same PC. This was used in the early days of rqt testing, when the links were not ready to be tested alongside it. It still serves as a convenient way to test key parts of the interface (e.g. visual layout) if the required hardware to run the links are not immediately available.

To link rqt with SITL, simply run rqt and launch the SITL and the MAVROS scripts as instructed in [Ardupilot's documentation](https://ardupilot.org/dev/docs/ros-sitl.html). You should see the "Aircraft 1" field getting populated. Note that in this setup, rqt only supports single aircraft usage and without the functionality of the command window (this is because command window is set to send the information through Yonah's triple-redundant links, while SITL runs on our localhost). 

## Design Decision

There are a few design decisions made that led to this configuration. The few key factors are

- It must be intuitive/easy to navigate through for users using the UI - a key requirement for OGC!
- User can see the important information quickly (in case of emergencies)
- Easy to see under less than ideal lighting conditions (e.g. under the bright sun)

Therefore, we decided to layout the rqt based on Figure 1.1. Human eyes tend to look from left to right, top to bottom, hence the most important information was placed on the top left: The waypoint information and percentage completion of the mission. Our target users are ground operators who are tasked to just fly the drone without a deep technical background; to them knowing the progress of the mission is more important than the airspeed, altitude, or even GPS coordinates of the aircraft (one reason why we opted not to use a map layout, unlike conventional ground control software).

The next instinctive segment to look at is the summary window/aircraft info. We used a summary window to allow the user to obtain crucial information about the aircraft (e.g. airspeed, altitude) without even clicking once. However, should the user need to see more detailed information, he can still do so by visiting the aircraft info window which is just one click away.

All the command buttons are centralised at the bottom of the window, where it won't distract the user's view angle so the user can focus on the top 2 important fields. The most important command buttons (Arming, disarming, and sending an aircraft on an autonomous mission) are located at the first row with the largest button sizes, allowing the user to quickly identify these buttons should emergency cases arise

Overall, the layout is designed such that the user can quickly see key information and send commands easily without having to search too long for the button. We briefly considered making a different colour scheme for rqt (see figure below), but considering the lighting conditions on the field, we decided a light theme is best suited for our purpose. Along with that, we also designed the colour of the field to change should it reach a certain threshold, e.g. if the airspeed fell below the stall speed of the aircraft, the text field would be highlighted in red.

## Guarding against human mistakes

In a system, human mistakes are the most dangerous, yet most preventable cause of an accident. Therefore, rqt as a frontend needs to have safeguards to protect the system against as many human mistakes as possible. This is done through several methods such as confirmation windows and automated change. 

A confirmation window will be triggered when the user makes certain important decisions or when the user skips certain steps. For example, ARM and DISARM buttons all have a confirmation window to prevent accidental clicks which can cause tragic accidents to happen. This confirmation window is also present when the user tries to ARM the aircraft before performing a pre-flight checklist. 

Another preventive measure is the syncing of the aircraft info tab and the command window drop-down menu tab (see image below). When the user selects an aircraft info tab, the command window drop-down menu will automatically change to follow the aircraft info tab. This is to prevent the user from sending a command to the wrong aircraft because they are looking at the information of one aircraft but the command window is set to send to another aircraft. 

![rqtsynced.png](images/ogc/development/rqt/rqtsyncedannotated.png)

# Insights

Having worked on the user-interface for the past 3 months, our chief rqt developer, Dani (@The_Grandmaster) would like to share some insights and tips from his development journey:

"I embarked on this process with basic knowledge on python, did only one project with ROS before and a complete stranger to Qt or rqt. But I think looking back there are a few tips that I wish I could tell myself developing this

1. Follow the tutorial, but more importantly look at the developed rqt plugins and see how they do it. This is because the tutorial doesn't really teach you a lot about the Qt framework part (for example, how to make a button do something, or assign data from a textbox to a variable). I have listed down some resources that I used and find it very helpful inside Annex A
2. Generally, try not to use the .ui file if your application is very complex in terms of layout or if you are developing for a dynamic layout. In the tutorial, you will be guided to use a .ui file to generate your layout, but I would recommend to not use it if you have a lot of elements (like the rqt I am developing) because personally I find it really hard to add an element in a .ui file by manually modifying the file (you can try it for yourself!). I don't know whether I am just not proficient enough in using .ui file, but I find it way easier to just declare a textbox on the python file itself. Also it makes it easier if you need to repeat elements which you can do easily by using a loop in python. I don't know whether there is a shortcut to do this in a .ui file, but as far as I know, if you want to repeat elements in the .ui file you would need to write each element manually. 
3. DO NOT use Qt Designer. Qt designer is a developer tool that will automatically generate a .ui file just by dragging and dropping elements (such as textbox or buttons). Although it is a good first step to know what are the elements inside Qt, setting it up for ROS environment is a hassle that is not worth your time (at least from personal experience). Also in line with the previous point, I prefer adding the layout elements using python instead of modifying a .ui file (which is what Qt Designer does).
4. If you are writing using python, google for pyqt instead of qt when you do a google search. This is because qt is written in c++ meanwhile pyqt is the python version of the Qt framework. (I know this sounds dumb, but it took me weeks before I realized this difference)
5. Start with small steps! Try to achieve something small first (like putting a button in the layout and connecting it to a function that does something) before moving on to the bigger picture. Slowly work your way up and don't be too intimidated reading the Qt documentation. If you are stuck try searching for code samples and see how they do it."

# Moving forward

The following improvements need to be made to the existing rqt user interface:

**Complete move away from using a .ui file**. Right now, the interface still uses a .ui file for basic layout

**Improvement on command window UI**. As the OGC expands to include more features, the UI would inevitably become more cluttered with command buttons. One potential improvement would be to display only the most important commands (e.g. Arm, Disarm) in the main window, with a separate popup window reserved for other, less important commands.

**Dynamic UI**. The existing GUI will display up to 10 aircraft windows, _even if there are less than 10 aircraft_ in the actual operation. In order to hide inactive windows, a dynamic UI configuration is required.

**Proper data saving mechanism**. Should the system crash and recover, rqt will start anew and will not keep any data from the previous run.

Further enhancements are also being tracked on our [Github Issues tracker](https://github.com/yonahbox/Yonah_ROS_packages/issues/29).

# Conclusion

This concludes our coverage of the rqt graphical user interface. In the next and final part, we will describe miscellaneous packages which perform hidden - but equally important - tasks in our Ops Ground Control.

Our list of contributors can be found [here](https://github.com/yonahbox/Yonah_ROS_packages/wiki/Ops-Ground-Control-(OGC)#contributors)

Signing out,

(insert usernames)

Yonah

## Annex A

Useful rqt resources
- [rqt wiki page](http://wiki.ros.org/rqt)
- [rqt tutorials](http://wiki.ros.org/rqt/Tutorials)
- [Existing rqt plugins](http://wiki.ros.org/rqt/Plugins)
- [PyQt Beginners guide with code samples](https://pythonbasics.org/pyqt-hello-world)
- [Another guide to PyQt](https://www.tutorialspoint.com/pyqt/pyqt_introduction.htm)