# Required Software

This section lists the key software packages required to operate Yonah's ROS Packages

# Common

Software that is required on the air and ground as well as the AWS server

## TDLib

**Description**

The Telegram Database Library is used for our telegram communication which is the main communication method between aircraft and ground. This is not required on the AWS Server. 

## Syncthing

**Description**

Syncthing is a third party software that we use in order to sync all our operation files (identifiers, mission) across all aircrafts and ground systems. 

# Air

Software required on air side

## ROS Noetic (Base)

**Packages**
* Data (Tech)
* SMS (Tech)
* OGC

**Description**

ROS Framework on aircraft. No desktop requirements needed

# Ground

Software required on ground side

## ROS Noetic (Desktop)

**Packages**
* OGC

**Description**

ROS Framework on GCS. Basic desktop features required (RQT)

