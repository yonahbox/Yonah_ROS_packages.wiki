# Introduction
## What is rqt?
rqt (or ROS Qt) is a software framework of ROS that implements the various GUI tools in the form of plugins. It is based on the [Qt framework](https://www.qt.io/) and users can write a custom plugin using python or C++. rqt supercedes the former GUI tools of ROS rxtools, which now is deprecated since ROS groovy. 

## Who is rqt for?
rqt is very useful for those who need a more visual look to their project (e.g. having a control window instead of typing terminal commands) or for those who need to represent a set of data received graphically (e.g. displaying bar charts or progress bars). However, do note that since it is based on the ROS environment, you must already have ROS installed before using rqt.

# Code Architecture
The code is roughly split into 3 parts, the code that determines the UI and layout, the code that handles the input-output (IO) of data and lastly the part of code that supports miscellaneous features. Since it is a GUI (Graphical User Interface) it doesn't really have much data processing other than adding prefixes to the data received (such as adding units to the data).

## User Interface (UI)
This is the part of the code that deals with the UI aspect of the rqt. Since our rqt was developed on top of the tutorial version of rqt (link here), it has a similar code structure to the tutorial rqt.  

When the script is executed, it reads through my_module.py. It then loads the layout in the main_window.ui. In this case, the main_window only contain a vertical box layout with 2 columns which will be populated by the widgets. The main layout is split into several sections, mainly command_window, aircraft_info and waypont_window. Each section has its own python file where the section will be populated by its own set of widgets.

For waypoint_window and aircraft_info, the python file is purely for UI purposes. However, the command_window due to its nature has both the UI elements and the I/O functionality for each of the UI element. 

Other than the main 3 sections on the main-page of rqt, there are other UI elements such as pop-up windows and warning-windows. These are located in the popup_window.py file.

## Input Output (I/O)
###Input
The rqt receives input from several sources. These sources are:

- Ground Despatcher
- Status Text Handler

Ground despatcher publishes information to rqt through ROS publisher/subscriber function. rqt receives 2 types of message from ground despatcher, namely Regular Payload and On Demand text. 

Regular Payload is a message type that consists of crucial aircraft information such as airspeed, altitude, GPS location, etc (more on RegularPayload link here). The ground dispatcher takes the message, decode it and send it to rqt through the ogc/from_despatcher/regular topic. The rqt then receives the message, obtain the aircraft id of the sender and display all the relevant information to the respective UI elements. For example, the current waypoint and the total waypoint is used to display the waypoint progress bar, and altitude is displayed both in the summary page and in the individual aircraft page.