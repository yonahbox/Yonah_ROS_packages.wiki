# Introduction

Being an autonomous cargo drone, there will be many scenarios where the destination location will not have trained personnel to handle the drone safely after the cargo has been collected. RFF was developed in order to allow return flights to be safe and autonomous without adding the need to train additional personnel at each destination location. 

One of the main tasks of RFF is to implement a physical button which can be pressed by anyone near the plane after the payload has been received to trigger the plane to continue on its mission, be it to the next destination or back to the base for refuelling and recharging. 

This button will not require any communcation from the operators on base in order to check if everyone is clear of the aircraft in order to arm the plane safely. There is also no need to send the next route. This is because in some areas, there may not be any connection for the plane to receive data quickly and reliably.

# Overview

The physical button will be able to be pressed by the receiver once the cargo has been obtained and they are ready to send the plane off to its next destination. There is a 10s delay after the button is pressed before the plane is armed and ready for takeoff so that the person has ample time to move clear of the rotating propellers. The next mission is then automatically loaded and the plane will takeoff. 

# Code architecture

## Button

The button uses the Teltonika RUT955 Router's I/O ports in order to detect when it is activated. The circuit is closed when the button is activated and the code checks the status using `gpio.sh get DIN1` every 0.5s. If the button is held down for more than 2 seconds, the code will register the activation and trigger the arming events after a countdown. 

## Sounds and lights

During the countdown, there will be lights and sounds flashing in order to warn everyone nearby to stay clear. These are controlled by the Beaglebone Black as well as the output of the RUT955. They will continue sounding and flashing until the arming command has been executed successfully. 

# Misc