# Required Hardware

This section lists the key hardware required to operate Yonah's ROS Packages

# Common

Hardware that is required on both air and ground sides

## RUT955 Cellular Router

![RUT955](images/ogc/development/sms-link/rut955.png)

Connects the aircraft and the GCS to the Internet and SMS communication through the cellular network. Any cellular router would work, but the code is written specifically for the RUT955. It should be able to work with all Teltonika RUT*** models, but any other models may require tweaks to the code. 

## SIM Card

The SIM card allows us to connect to the internet and cellular networks. Without this the router would be useless. 

## Rockblock 9603

![Rockblock 9603](images/ogc/development/sbd-link/9603.jpeg)

The rockblock connects us to Iridium satellites in order for the SBD node to work. Other satellite devices will work, but some modification of the code may be required. 

# Air

Hardware that is required exclusively on air side

## Beaglebone Black

![Beaglebone Black](images/BBB.png)

We use a Beaglebone Black as a companion computer to run all our custom software. It is linked to the router for communication with the ground. It is also the device which stores the mission files which will be needed by the autopilot. 

## Cube Black

![Cube Black](images/Cube.png)

The cube is the autopilot responsible for piloting the aircraft. 

## Button & Buzzer

![Button](images/ogc/development/rff/Button.jpg)![Buzzer](images/ogc/development/rff/Buzzer.jpg)

The button and buzzer are crucial in the safe operation of Nemo. The button is used to let the plane know when it is safe to take off again, and the buzzer is able to warn people around the aircraft to stay clear when it is about to be armed. Any passive button and continuous internal buzzer that can achieve the same objectives can be used. 

# Ground

Hardware that is required exclusively on ground side

## Laptop

A laptop with Ubuntu 16.04 or 20.04 is required to run the Ground Control System to control a fleet of aircraft. 