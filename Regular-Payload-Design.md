# Introduction

Regular Payload is a custom message that delivers key information regarding the aircraft from the aircraft to the ground side. It is used to reduce the size of data transferred between the air and the ground side by converting every entry into an integer. 

# Overview

### Code Architecture

The message is initialised in `self.entries` under `/ogc_ws/src/despatcher/scripts/[regular.py](http://regular.py).` The values of each entry is passed from `air_despatcher.py` into methods in `regular.py` which converts it into a `RegularPayload` message and send it back to the `air_despatcher` to be sent to the ground.

On the ground, `gnd_despatcher.py` receives the regular payload and parse the data using the `convert_to_rosmsg` method in `regular.py` and publish it to `rqt_mypkg` as a ROS message defined in `RegularPayload.msg`

## Data Structure

Sample of Regular Payload

`r 1 2 0 5 0 0 0 0 37 6193 -122 -3766 5 0 0 0 0 11 1596009073`

| Entries | Data Type      | Name                       | Sample Entry | Details                                                                                                                     | Units |
|---------|----------------|----------------------------|--------------|-----------------------------------------------------------------------------------------------------------------------------|-------|
| 0       | string         | Regular Payload identifier | r            | Informs that the message is a regular payload message                                                                       | -     |
| 1       | unsigned char  | is_aircraft                | 1            | Identifier to show that the message is from Air to Ground                                                                   | -     |
| 2       | unsigned char  | aircraft id                | 2            | ID number of the aircraft that sends the RegularPayload message                                                             | -     |
| 3       | unsigned char  | airspeed                   | 30           | Airspeed of the aircraft                                                                                                    | m/s   |
| 4       | short          | altitude                   | 226          | Relative altitude                                                                                                           | m     |
| 5       | unsigned char  | arm status                 | 1            | 1 if aircraft is ARMED and 0 if it is DISARMED                                                                              | -     |
| 6       | unsigned char  | battery health             | 1            | 1 if quad-battery is healthy and 0 if unhealthy                                                                             | -     |
| 7       | unsigned char  | fuel health                | 1            | 1 if fuel system is healthy and 0 if unhealthy                                                                              | -     |
| 8       | unsigned char  | groundspeed                | 30           |                                                                                                                             | m/s   |
| 9       | signed char    | latitude                   | 2            | integer value of the latitude                                                                                                                            | -     |
| 10      | short          | second latitude            | 2315         |                                                                                                                             | -     |
| 11      | unsigned char  | longitude                  | 102          |                                                                                                                             | -     |
| 12      | short          | second longitude           | 6857         |                                                                                                                             | -     |
| 13      | unsigned char  | aircraft mode              | 0            | Flight mode the aircraft is in (conversion is done through this table http://wiki.ros.org/mavros/CustomModes or see Annex A | -     |
| 14      | unsigned char  | throttle status            | 1            | 1 if throttle is on and 0 if not                                                                                            | -     |
| 15      | unsigned char  | vibration status           | 20           | Vibration of the aircraft                                                                                                   | m/s/s |
| 16      | unsigned char  | VTOL status                | 0            | 1 if aircraft is in VTOL mode, 0 if it is not                                                                               | -     |
| 17      | unsigned short | current waypoint           | 0            | Current waypoint                                                                                                            | -     |
| 18      | signed char    | total waypoint             | 10           | Total waypoint loaded                                                                                                       | -     |
| 19      | unsigned int   | UNIX timestamp             | 1591089280   |                                                                                                                             | s     |
## Annex A:
| Numeric | String       |
|---------|--------------|
| 0       | MANUAL       |
| 1       | CIRCLE       |
| 2       | STABILIZE    |
| 3       | TRAINING     |
| 4       | ACRO         |
| 5       | FBWA         |
| 6       | FBWB         |
| 7       | CRUISE       |
| 8       | AUTOTUNE     |
| 10      | AUTO         |
| 11      | RTL          |
| 12      | LOITER       |
| 14      | LAND         |
| 15      | GUIDED       |
| 16      | INITIALISING |
| 17      | QSTABILIZE   |
| 18      | QHOVER       |
| 19      | QLOITER      |
| 20      | QLAND        |
| 21      | QRTL         |