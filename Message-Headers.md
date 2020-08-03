# Overview

Every message transmitted across the OGC's links come with their own message headers. A breakdown of the headers is as shown:

![Message-Headers](images/development/despatchers/message-headers/message-headers.png)

* **Rockblock Prefix**: This is the prefix which is attached when sending messages using the RB-2-RB method over the SBD Link
    * When sending a binary compressed regular payload, the Rockblock Prefix takes the following form: **"RB" + <serial number of recipient Rockblock>** in bytes form. 5 bytes.
    * When sending other messages, the Rockblock Prefix takes the following form: **"RB00" + <serial number of recipient Rockblock>**, in plaintext. 9 bytes.
* **Message Headers**: Prefixes/Suffixes that are attached to ALL messages
    * **Msg Prefix**: Lists the category which the message falls under. 1 byte.
    * **Air/Gnd Identifier (AG ID)**: Determines whether the message originated from an aircraft or GCS. 1 = Originated from aircraft, 0 = originated from GCS. 1 byte.
    * **Air/Gnd Number (AG NO)**: Number that is associated with the aircraft or GCS. For example, if the message originated from Aircraft 2, then this field contains "2". 1 byte.
    * **UNIX Timestamp**: Contains the UNIX Timestamp _at the time when the message was transmitted from the aircraft_. 4 bytes.
* **Data**: This is the main payload, which can be up to 30+ bytes. Note that the entire message -- including its headers -- should not exceed 50 bytes.

# Message Categories

See the message category documentation for a full list of messages and the categories which they belong under. @TODO: Insert link

# Software Breakdown

The Rockblock Prefix is handled within the SBD Link Node. See the SBD Link Documentation on how the prefix is added.

The rest of the headers are handled by the despatcher nodes. @TODO: Add brief description on how headers are handled

# Adding a new header

@TODO