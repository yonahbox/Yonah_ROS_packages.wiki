# Syncing via Telegram Link
*note: this work is still in beta and not considered stable for use just yet*

## About

This makes use of the file sending function in Telegram in order to help with our file syncing across devices. While Syncthing will be the primary method for syncing, we have decided to pause it on a flying aircraft in order to reduce risks of changing files that are being used. As such, we need a method which can push an update to the aircraft if there is an emergency and the route needs to be changed on the go. 

## How it works

We currently use the file sending method as detailed in the [Telegram Link](Telegram-Link#Sending-files). 

### Identifiers

For identifiers, it is straight forward as it is only 1 file. The updated file will just be sent to the specified aircraft using Telegram. 

### Waypoint and Mission files

We need to be able to identify which file needs to be updated so that we do not waste time and money sending files which are already up-to-date. This is why each file will have update times written in them which the code is able to read and compare. When the Telegram sync button is pressed, the GCS will first get all the timestamps of each file in the folder and send them to the aircraft. On receiving this information, the aircraft will compare the received timestamps to those on its own files. It will then request the files which are outdated from the GCS and the GCS will send those files. 

### Potential Caveats

As extensive testing has not yet been done, both the syncthing and telegram methods have only been tested individually. We will need to find out how these two methods will interact with each other before proceeding further. 