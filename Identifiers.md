# Identifiers

## About
To work in a multiple-aircraft scenario with multiple unique communication links, we needed an addressing method to uniquely identify each aircraft and ground control station (GCS) irrespsective of the link. We decided to identify each device with 2 integers.

| Digit | Range | Description								|
| :---:	| :---:	| :---	 									|
| 0		| 0,1	| Device Type, 0 - Aircraft, 1 - GCS 		|
| 1		| 1-255	| System ID, Unique integer for each device	|

These identifiers along with their respective information are stored in a JSON file stored in `$HOME/Sync/identifiers.json`. 

## The JSON file
The general format of the file is as follows
```
{
	"ground": [
		{
			"label": "string"
			"id": integer,
			"imei": "string",
			"number": "string",
			"rb_serial": "string",
			"telegram_id": integer,
			"syncthing_id": "string"
		},
		...
	],
	"air": [
		{
			"label": "string"
			"id": integer,
			"imei": "string",
			"number": "string",
			"rb_serial": "string",
			"telegram_id": integer,
			"syncthing_id": "string"
		},
		...
	],
	"sbd_details": {
		"rock7_username": "string",
		"rock7_password": "string",
		"aws_url": "string"
	}
}
```
### device
This is the object containing all the required information about a specific device. This object will be referred to as `device` from now on
| Name			| Data type	| Description	|
| :---			| :---:		| :---			|
| label			| string	| This is short description of the device, does not affect the code itself, it is more of a human benefit |
| id 			| uint8_t	| unique integer identifier of the device, provided by the identifiers class when new device is created. This is the system id mentioned in the [message headers](Message-Headers) section |
| number		| string	| Phone number associated with the device |
| imei			| string	| IMEI number of the rockblock module for that device |
| rb_serial		| string	| serial number of the rockblock module for that device |
| telegram_id	| number	| telegram user_id for the phone number specifier, this value may not be present as it is only added if the phone number is successfuly added to a devices contacts |
| syncthing_id	| string	| syncthing device id, this is used for file syncing. Similar to telegram, this may not be present and is only added if the syncthing node is able to startup properly |

### ground

List of `device` objects for every GCS

### air

List of `device` objects for every aircraft

### sbd_details

Contains information required for the SBD link server communication link

## Generating the list of valid devices

Among the superset of `device` objects in the JSON file, a subset will be defined as **valid devices**, with their IDs known as **valid ids**. The purpose of having this subset is to ensure that a command does not accidentally get sent to an aircraft that is not scheduled to fly

For example, among a fleet of 10 aircraft in a delivery node, all 10 aircraft are listed in the JSON file. If, on a particular day, Aircraft 5 is on the ground undergoing maintenance while the others are flying missions, we don't want the ground operator to send commands to Aircraft 5 by accident!

However, manually specifying the valid devices and syncing them across all aircraft and GCS prior to each mission is time consuming and prone to errors. The existing [file syncing systems](File-Syncing) can help to sync the JSON file, but it doesn't help to solve human error (e.g. specifying a wrong ID for a particular device). The Fall 2020 upgrades to the Identifier system introduce a simple way to generate a list of valid devices and sync them across all aircraft/GCS,

### Ground side

### Admin Server Side

### Air Side

### Adding a new device

## Identifiers class

The identifiers class handles all the interactions with the `identifiers.json` file. When an instance of the class is initialized, it reads the file and stores all the information in several lists. 

The class includes methods to get information from the files and add/edit information to the file. There are also 2 methods to check if any message received from the links originated from a valid sender. Description of each method is available in the `identifiers.py` file as comments in the code.

These methods are exposed to the rest of the system as ROS services through the `identifiers_server` node

## identifiers_server

This node creates the following services

| Service 						| Service Type							| Description 	|
| :---							| :---									| :---			|
| /identifiers/get/number		| [GetDetails](#GetDetails)			| Get phone number associated with an identifier |
| /identifiers/get/imei 		| [GetDetails](#GetDetails)			| Get imei number associated with an identifier	|
| /identifiers/get/serial 		| [GetDetails](#GetDetails)			| Get serial number associated with an identifier	|
| /identifiers/get/ids 			| [GetIds](#GetIds)	 				| Get list of all ids that exist in the identifiers file |
| /identifiers/get/telegram_id 	| [GetDetails](#GetDetails)			| Get telegram_id associated with an identifier	|
| /identifiers/get/all 			| [GetAllDetails](#GetAllDetails)		| Get the device object associated with an identifier	|
| /identifiers/self/imei 		| [GetSelfDetails](#GetSelfDetails)	| Get imei number of own device	|
| /identifiers/self/serial 		| [GetSelfDetails](#GetSelfDetails)	| Get serial number of own device |
| /identifiers/self/sbd 		| [GetSBDDetails](#GetSBDDetails)		| Get SBD details needed for SBD communication	|
| /identifiers/add/device 		| [AddNewDevice](#AddNewDevice)		| Add a new device to the identifiers file	|
| /identifiers/add/telegram_id 	| [EditDevice](#EditDevice)			| Add the telegram_id for an existing device	|
| /identifiers/edit/device 		| [AddTelegramId](#AddTelegramId)		| Edit an existing device in the identifiers file	|
| /identifiers/check/proper 	| [CheckSender](#CheckSender)			| Perform a proper check to see if message was sent by a valid sender	|
| /identifiers/check/lazy 		| [CheckSender](#CheckSender)			| Perform a lazy check (Check message headers) to see if message was sent by a valid sender. Mainly used in SBD rockblock to rockblock communication |

## Services

### GetDetails

This service type is to get some specific information about a certain device. 
It expects a valid system id as its input and returns the information requested. 

If the requested information is a string the value will be stored in the `data` attribute.
If the requested information is an integer, it will be stored in the `data_int` attribute.

All services using this service type return information about the opposite device type. i.e If the device is an aircraft, it will return information about a GCS and if it is a GCS, it will return information about an aircraft.

### GetIds

This service type is to get all the identifers that currently exist. It does not expect any input.
Two `uint8_t` arrays are returned, `air_ids` contains all the identifiers in use for aircrafts and `ground_ids contains all the identifiers in use for GCS.

### GetAllDetails

This service type returns all the editable details about a specific device. It expects two inputs, `id` and `is_air`.
`id` is the system id of the device we need information about
`is_air` is a boolean specifying the device type. `True` represents an aircraft and `False` represents a GCS.

It returns the following strings, their description is available in the [device](#device) section
 - `label`
 - `number`
 - `imei`
 - `rb_serial`

### GetSelfDetails

This service type returns specific information requested about the device the code is currently running on (information about itself)
This service does not expect any input and returns the value requested in the `data` attribute

### GetSBDDetails

This service type returns the information needed by the SBD link to perform its server communication.

It does not expect any input and return the following strings
 - `username`
 - `password`
 - `url`

### AddNewDevice

This service type is used to add a new device into the identifiers file. It is designed to be used by the rqt gui.

This service expects the following input, their description is available in the [device](#device) section. `is_air` is a boolean value representing the device type as mentioned in [GetAllDetails](#GetAllDetails)

| Attribute | Type 		|
| :---		| :---:		|
| label		| string 	|
| is_air	| boolean	|
| number	| string	|
| imei 		| string 	|
| rb_serial | string 	|

The service returns a boolean value indicating whether the operation was succesful.

### EditDevice

This service is used to edit an existing device in the identifiers file.

The service has the following inputs

| Attribute | Type 		| Required 	|
| :---		| :---:		| :---:		|
| id 		| uint8_t	| True		|
| is_air	| boolean	| True		|
| label		| string 	| False		|
| number	| string	| False		|
| imei 		| string 	| False		|
| rb_serial | string 	| False		|

Only the information being changed has to be provided, the remaining are optional.

The service returns a boolean value indicating whether the operation was succesful.

### AddTelegramId

This service is used to add the telegram user_id for a specific device. It is sent by the `telegram_link` node.

The service expects the following inputs

| Attribute 	| Type 		|
| :--- 			| :---: 	|
| number 		| string 	|
| telegram_id	| int64_t	|

The service returns a boolean value indicating whether the operation was succesful.

### CheckSender

This service type is used to check if an incoming message was sent by a valid sender. It expects two inputs

| Attribute 	| Type 		| Description 	|
| :---			| :---: 	| :---			|
| details 		| string 	| The lazy check expects the message itself while the proper check expects the identifying information <br> user_id for telegram<br> phone number for SMS<br> serial number for SBD
| link 			| uint8_t	| Possible values are:<br> 0: Telegram,<br> 1: SMS,<br> 2: SBD |

The service returns a boolean value indicatio whether the message was sent from a valid sender
