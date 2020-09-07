# Required Software

This section lists the key software packages required to operate Yonah's ROS Packages

* [Common](#Common)
* [Air](#Air)
* [Ground](#Ground)

# Common

Software that is required on the air and ground as well as the AWS server, unless otherwise stated. Detailed instructions can be found [here](Software-Installation).

## Ubuntu 20.04

Ubuntu is the operating system that we use for our aircraft, ground as well as AWS. We use the minimal install on the air side, but a normal install is fine on the ground station. Refer to [software installation](Software-Installation#Script-Method) for a detailed guide on how to install Ubuntu 20.04 on the beaglebone black industrial. 

### TDLib

The Telegram Database Library is used for our telegram communication which is the main communication method between aircraft and ground. This is not required on the AWS Server. 

### Syncthing

Syncthing is a third party software that we use in order to sync all our operation files (identifiers, mission) across all aircrafts and ground systems. 

### Paramiko

Paramiko is the SSH module that we use for our ssh connections within our systems. This allows for data to be transferred between devices easily and securely. 

### tmux

tmux allows multiple terminal sessions to be accessed simultaneously in a single window, to allow all our nodes to be visible to the user. 


# Air

Software required on air side

## ROS Noetic (Base)

**Packages**
* Data (Tech)
* SMS (Tech)
* OGC
* Mavros

**Description**

ROS Framework on aircraft. No desktop requirements needed

# Ground

Software required on ground side

## ROS Noetic (Desktop)

**Packages**
* OGC
* Mavros

**Description**

ROS Framework on GCS. Basic desktop features required (RQT)

