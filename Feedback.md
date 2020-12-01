# Feedback Message System

During a mission, it is useful for the Ground Operator to know whether a G2A command sent to the aircraft was successfully sent and acted upon. The feedback message system aims to address this requirement.

## Algorithm Overview

The feedback message system is designed to give two types of feedback:

1. **Single-Tick Feedback**: The command is successfully sent from the GCS on either of the three links (similar to the "single-tick" sent message in Telegram)
2. **Double-Tick Feedback**: The command has been received and acted upon by the aircraft (similar to the "double-tick" read message in Telegram)

> **TO-DO**
>
> The current feedback message algorithm only does single-tick feedback. Double-tick feedback is not ready.

### Single-Tick Feedback

Feedback will be displayed to the Ground Operator on whether a G2A command has succeeded or failed in getting sent out. Two methods are used to detect success or failure

**Link-based feedback**: Various functions within each link node will provide feedback on whether they succeeded or failed in sending out the command. E.g. in the SMS link node, the `send_sms` function detects whether the router was able to send an SMS.

**Timeout**: Each G2A command sent out will be tracked using a countdown timer. When the timer reaches zero, a "Timeout" incident is triggered - the command is assumed to have been lost, hence a failure message is displayed to the user.

## Timeout Module