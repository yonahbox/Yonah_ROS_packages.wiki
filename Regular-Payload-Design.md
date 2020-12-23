# Introduction

Regular Payload is a custom message that delivers key information regarding the aircraft from the aircraft to the ground side. It is used to reduce the size of data transferred between the air and the ground side by converting every entry into an integer. 

# Overview

### Code Architecture

The message is initialised in `self.entries` under [`/ogc_ws/src/despatcher/scripts/regular.py`](https://github.com/yonahbox/Yonah_ROS_packages/blob/dev/ogc_ws/src/despatcher/scripts/regular.py). The values of each entry is passed from `air_despatcher.py` into methods in `regular.py` which converts it into a `RegularPayload` message and send it back to the `air_despatcher` to be sent to the ground.

On the ground, `gnd_despatcher.py` receives the regular payload and parse the data using the `convert_to_rosmsg` method in `regular.py` and publish it to `yonah_rqt` as a ROS message defined in `RegularPayload.msg`

## Data Structure

Sample of a Regular Payload `r 1 2 0 5 0 0 0 0 37 6193 -122 -3766 5 0 0 0 0 11 1596009073`

| Entries | Data Type      | Name                       | Sample Entry | Details                                                                        | Units |
|---------|----------------|----------------------------|--------------|--------------------------------------------------------------------------------|-------|
| 0       | string         | Regular Payload identifier | r            | Informs that the message is a regular payload message                          | -     |
| 1       | unsigned char  | Device Type                | 1            | Type of device that the message originated from.1 = Originated from aircraft, 0 = originated from GCS.                      | -     |
| 2       | unsigned char  | SYS ID                     | 2            | ID that is associated with the aircraft or GCS. E.g. if the message originated from Aircraft 2, then this field contains "2".                | -     |
| 3       | unsigned char  | airspeed                   | 30           | Airspeed of the aircraft                                                       | m/s   |
| 4       | short          | altitude                   | 226          | Altitude of the aircraft                                                       | m     |
| 5       | unsigned char  | arm status                 | 1            | 1 if aircraft is ARMED and 0 if it is DISARMED                                 | -     |
| 6       | unsigned char  | battery health             | 1            | 1 if quad-battery is healthy and 0 if unhealthy                                | -     |
| 7       | unsigned char  | fuel health                | 1            | 1 if fuel system is healthy and 0 if unhealthy                                 | -     |
| 8       | unsigned char  | groundspeed                | 30           | Groundspeed of the aircraft                                                    | m/s   |
| 9       | signed char    | latitude                   | 2            | integer value of the latitude                                                  | -     |
| 10      | short          | second latitude            | 2315         | decimal value of latitude                                                      | -     |
| 11      | unsigned char  | longitude                  | 102          | integer value of the longitude                                                 | -     |
| 12      | short          | second longitude           | 6857         | decimal value of longitude                                                     | -     |
| 13      | unsigned char  | aircraft mode              | 0            | Flight mode the aircraft is in (conversion is done through this table http://wiki.ros.org/mavros/CustomModes or see Annex A | -     |
| 14      | unsigned char  | throttle status            | 1            | Percentage of throttle (0 when throttle at 0% and 1 at 100%)                   | -     |
| 15      | unsigned char  | vibration status           | 20           | Vibration of the aircraft                                                      | m/s/s |
| 16      | unsigned char  | VTOL status                | 0            | 1 if aircraft is in VTOL mode, 0 if it is not                                  | -     |
| 17      | unsigned short | current waypoint           | 0            | Current waypoint                                                               | -     |
| 18      | signed char    | total waypoint             | 10           | Total waypoint loaded                                                          | -     |
| 19      | unsigned int   | UNIX timestamp             | 1591089280   |                                                                                | s     |

## Editing Regular Payload
In order to edit the Regular Payload, there are a few places where the code needs to be modified to add/remove an entry.

1. `RegularPayload.msg`
This is located at `ogc_ws/src/despatcher/msg` and the file contains the entries of a `regular_payload` message. The first column is the data type and the second column is the variable name.

2. `regular.py`
It is located at `ogc_ws/src/scripts`, and this is where the parsing of the `RegularPayload.msg` is done. The fields that needs to be changed are
    - `struct_cmd` 
    The `struct_cmd` represents the raw `RegularPayload` fields that hasn't been condensed (for example on `struct_cmd` we see 2 latitude entries, which will be condensed into 1 entry in `RegularPayload.msg`). Each letter represent the data type of the entry according to the python's [Format Characters](https://docs.python.org/3.7/library/struct.html#format-characters). 
    - `convert_to_rosmsg`
    This function is used in converting the `RegularPayload.msg` received in the `gnd_despatcher.py` to a ROS message which `rqt` can read.
    - `self.entries` in `air_payload.__init__()`
    This is where the `struct_cmd` values are initialised. Every entry is initialised with a 0 value to prevent any error in the handling of the data. It is important to note that these entries are modified by different methods in the `air_payload` class (e.g. `get_GPS_coord`). Hence make sure that any changes made to the `RegularPayload` might require a change to the method as well. For example, changing `airspeed` entry into a float will require you to change `get_VFR_HUD_data` function as well.
    - [NOTE] if you are planning to add an entry, you must create a new method under `air_payload` class which is responsible for assigning a new value of the entry in `self.entries`.

3. `my_module.py`
This is located at `ogc_ws/src/yonah_rqt/src/yonah_rqt` and this is where the UI/display functions are located. To edit an entry there are a few sections that you must check beforehand
    - `regular_payload`
    The `gnd_despatcher.py` will pass the `RegularPayload.msg` as a ROS message as defined in `convert_to_rosmsg` and rqt receives it and pass it to `regular_payload` function. This is where the Signal-Slot is defined, if you are unclear about how a Signal-Slot function works, please refer to the [rqt wiki page](OGC-RQt). 
        - The important part of this is to check whether the entry is connected to the correct signal channel with the correct data type that is assigned to the channel (all the signals channels are defined in the `Communicate (QObject)` class. 
        - Then check whether the signal is connected to the correct function you want it to go, and the function that receives it (the slot) has the correct arguments to receive the data you pass it to.
        - Check the display function (the receiving function), and ensure that the data received is being converted to properly into the data type suitable for display (generally `string`).
> [NOTE] data for every entry is processed differently, hence you might need to change other things depending on what entry you are changing. For example, the `mode_status_display` uses list to convert the integer into a `MODE` that is located in `command_window.py`. Hence if you change the data type of this entry, you need to change the list in the `command_window.py` as well. Hence, it is important to know clearly how each entry is processed for display purposes

> [NOTE] To create a new entry and display it in the `rqt`, create a new signal channel, a new display function, and a new textbox where the data will be displayed. This requires an understanding of how I/O in rqt is processed, hence it is recommended for you to read the [rqt wiki page](OGC-RQt) first. 


## Annex A:
>| Numeric | String       |
>|---------|--------------|
>| 0       | MANUAL       |
>| 1       | CIRCLE       |
>| 2       | STABILIZE    |
>| 3       | TRAINING     |
>| 4       | ACRO         |
>| 5       | FBWA         |
>| 6       | FBWB         |
>| 7       | CRUISE       |
>| 8       | AUTOTUNE     |
>| 10      | AUTO         |
>| 11      | RTL          |
>| 12      | LOITER       |
>| 14      | LAND         |
>| 15      | GUIDED       |
>| 16      | INITIALISING |
>| 17      | QSTABILIZE   |
>| 18      | QHOVER       |
>| 19      | QLOITER      |
>| 20      | QLAND        |
>| 21      | QRTL         |