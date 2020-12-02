# Feedback Message System

During a mission, it is useful for the Ground Operator to know whether a G2A command sent to the aircraft was successfully sent and acted upon. The feedback message system aims to address this requirement.

## Algorithm Overview

The feedback message system is designed to give two types of feedback:

1. **Single-Tick Feedback**: The command is successfully sent from the GCS on either of the three links (similar to the "single-tick" sent message in Telegram)
2. **Double-Tick Feedback**: The command has been received and acted upon by the aircraft (similar to the "double-tick" read message in Telegram)

> **TO-DO**
>
> The current feedback message algorithm only does single-tick feedback. Double-tick feedback is not ready.

## Single-Tick Feedback Design

Feedback will be displayed to the Ground Operator on whether a G2A command has succeeded or failed in getting sent out. Two methods are used to detect success or failure

**Link-based feedback**: Various functions within each link node will provide feedback on status of the command. E.g. in the SMS link node, the `send_sms` function detects whether the router was able to send an SMS.

**Timeout**: Each G2A command sent out will be tracked using a countdown timer. When the timer reaches zero, a "Timeout" incident is triggered - the command is assumed to have been lost, hence a failure message is displayed to the user.

### UUID

Each G2A command needs to be tracked in order to determine whether that particular message has timed out. To track the commands, a Universally Unique Identifier (UUID) is assigned to each message. This UUID is stored in a `uuid` field in the custom `LinkMessage` ROS msg.

The uuid field is unsigned 8-bit. It starts from 0; for each successive G2A command sent out, it will increment by 1 until reaching 255, then wrapping around back to 0.

### Timeout Module


## Double-Tick Feedback Design

> **TO-DO**: This has yet to be implemented

The projected design for double-tick feedback also aims to let the Ground Operator know if a G2A command was successfully received and acted upon by the aircraft, or failed. As it is more difficult to detect remote success/failure, the following system is proposed:

1. **Detecting Success**: The air despatchers are designed to send an acknowledgement message when successfully executing a received G2A command. Receiving this acknowledgement message on the ground side indicates successs. The acknowledgement message will contain the uuid of the original G2A command in the payload.
2. **Detecting Failure**: The timeout counter will not reset until acknowledgement message for that G2A command is received; a timeout indicates that either the message or its acknowledgement was lost, and a failure message will be displayed to the user.

> **Note**
>
> The uuid of the original G2A command will be placed in the **payload** of the acknowledgement message, not the LinkMessage uuid field! The acknowledgement message will have its own separate uuid located in that field.