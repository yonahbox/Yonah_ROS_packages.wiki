# Introduction

Nemo is set up to be an autonomous cargo delivery drone which is capable of safely delivering items to inaccessible areas. While ardupilot does offer automous navigation, each destination is required to have it's waypoints manually loaded before this happens. Mission handling tries to make the loading of waypoint files as seamless and easy as possible. 

# Overview

Mission handling does not have it's own node and is integrated into the despatcher node. It adds a few features as follows: 

1. **Waypoint Folder**

    The waypoint folder is a located in `home/_user_/Sync/Waypoints` and contains all the files related to the mission. This includes waypoint files as well as mission files.

2. **Waypoint File**

    The waypoint file is a file containing the coordinates of each waypoint along the way to a particular destination, and only contains 1 takeoff and landing. This contains all the fields required in the `mavros/Waypoint.msg` message and adds an additional 'last modified time' for the purposes of [file syncing](File-Syncing). 

3. **Mission File**

    The mission file contains the names of waypoint files in the order that they are to be executed on what we term a "hop mission". This allows for a full delivery mission to be automated and does not require uploading of more files after each landing at a location. 

# Integration of mission handling

See the command table at [G2A](G2A#Commands) and [RFF](RFF) for how the commands interact with these features to make each mission as smooth and efficient as possible. 