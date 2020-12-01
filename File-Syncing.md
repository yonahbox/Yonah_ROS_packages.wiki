# File Syncing
*note: this work is still in beta and not considered stable for use just yet*

## About

With multiple aircrafts and some files (mission files, waypoint files, identifiers) which are needed by all devices, we needed a way to keep the files updated across all the devices so that they could all communicate with each other if needed. This inspired the need to have an automated, user-friendly file syncing system.

## Syncthing Method

[Syncthing](Syncthing) is a thrid-party software which is able to sync specified folders across all devices in a predefined network using peer-to-peer communication. 

## Telegram Method

Using the [Telegram](Sync-Telegram) link, we are also able to send updated files to a specific device to 'force' an update when Syncthing is down/paused. 

> @TO-DO
>
> Add picture of RQT button that is used to trigger a sync

## Fallover logic between both methods

For an aircraft, syncthing is designed to pause when the aircraft is on a mission (i.e. not in base; the aircraft could be flying, or landed at the delivery point). When the aircraft is in base, syncthing is active and the telegram method is disabled (@TODO: Clarify this!).

The reason behind this logic is to prevent undesired updates of the waypoint/mission files in the middle of a flight. When syncthing pauses, the telegram method becomes available to the ground operator, should they deem it necessary to manually update files on the aircraft (e.g. upload an emergency waypoint file to bring the aircraft back to base)

For the GCS, syncthing is always active. However, for any aircraft on mission, the GCS will not be able to update files via syncthing (since the aircraft is temporarily cut off from the syncthing network).

## Potential Improvements

Currently, the syncing logic requires internet connection to work. In the event of no cellular coverage, the fallback is to manually sync files via ssh file transfers. There is currently no method to do this in a simple manner.