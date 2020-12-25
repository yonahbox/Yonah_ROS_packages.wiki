# Planned Improvements to OGC

The following improvements are planned for Yonah's Ops Ground Control

## Despatchers

The air and ground despatchers are kept as separate nodes.

* The ground despatcher creates a new aircraft class for each aircraft, to monitor link status and heartbeat sending for each aircraft.
* The air despatcher monitors link status and heartbeat sending in its main class; it does not spawn a separate class for each GCS as the current assumes a single GCS in the overall system.

The "aircraft class" system used by the ground despatcher can be used by the air despatcher to accomodate **multi-GCS scenarios**. This would help to make both despatchers more symmetrical, making it easier to modularize the code for both nodes.

## Feedback Message System

## Headers module

The purpose of the headers module is to ensure that adding a new header is less troublesome since all handling of message headers is now consolidated in a single area. However, there are still several parts of the OGC code (e.g. RFF, SBD, Regular Payload) where the header implementation is still hardcoded.

In addition, the regular payload module is currently designed such that it it tightly integrated with the headers, so that any modification to the headers requires major modifications to the regular payload as well. This should be decoupled.

The improvements that can be made are:

* Fix all hardcoded header handling to use the headers module instead.
* Decouple the integration between headers and regular payload module.
* Maintain a list of parts in the OGC system that requires message header handling, so that it is easier to know where to change when modifying message headers.

## Identifiers

## SBD Link

### Detection of connected Rockblock modem

When the Rockblock 9603 modem is not connected, an exception is thrown in the log files and automatically restarts the SBD node. This is not an issue for the air side where the modem should always be connected. But for the ground operator side, there are two drawbacks to this design:

1. The ground operator does not know that the error is being thrown as the error is written to the log file instead of being displayed on RQT
2. There may be instances where it is preferable not to have the modem connected (e.g. when the ground station has low battery, when cellular connection at base area is reliable)

The proposed improvement is not to make the requirement of connecting the Rockblock modem a mandatory one for the ground side; the SBD node can still proceed to run but with a warning displayed to the ground operator.

### More flexible switch cmd handling

The current switch command logic (to switch between server and RB-2-RB methods) is functional, but has several drawbacks:

1. The switch state will lock down the entire SBD node and prevent the ground operator from sending any commands (if the SBD link is the main link) until the switch state is exited. This becomes more significant when there are more aircraft in operation.
2. The switch state is triggered the moment connection to the internet is lost; this means that it can be unneccessarily triggered when there is only a temporary loss of connection. Coupled with Issue 1, it can lead to the SBD node being locked down unnecessarily.
3. An edge case can occur when there is no internet connection on initialization but the ground operator has yet to define the valid air ids. In this case, the switch state will exit without sending switch commands to any aircraft.

A more flexible design is required for handling the switch command logic.

### Handing over of header and message handling to despatcher

There are a few messages that are handled internally within SBD (e.g. switch commands). The inspiration behind this was to avoid these messages making round trips from SBD to despatcher and back to SBD again, hence speeding up runtime. However, this means that SBD must separately import many modules that are normally only required by despatcher (e.g. headers), making the code clunky and difficult to change.

The proposed solution is to revert to the traditional method of passing all messages to the despatcher nodes, and then notifying SBD of any required changes only when necessary.

## Regular Payload module