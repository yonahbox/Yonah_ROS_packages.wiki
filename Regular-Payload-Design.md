# Introduction

Regular Payload is a custom message that delivers key information regarding the aircraft from the aircraft to the ground side. It is used to reduce the size of data transferred between the air and the ground side by converting every entry into an integer. 

# Overview

### Code Architecture

The message is initialised in `self.entries` under `/ogc_ws/src/despatcher/scripts/[regular.py](http://regular.py).` The values of each entry is passed from `air_despatcher.py` into methods in `regular.py` which converts it into a `RegularPayload` message and send it back to the `air_despatcher` to be sent to the ground.

On the ground, `gnd_despatcher.py` receives the regular payload and parse the data using the `convert_to_rosmsg` method in `regular.py` and publish it to `rqt_mypkg` as a ROS message defined in `RegularPayload.msg`

## Data Structure

Sample of Regular Payload

`r 1 2 0 5 0 0 0 0 37 6193 -122 -3766 5 0 0 0 0 11 1596009073`

[Regular Payload](https://www.notion.so/ef32d88056514b9586444718271837ac)

## Annex A:

[ArduPilot custom Nodes](https://www.notion.so/1e8e042b467c4125814c973058321c70)