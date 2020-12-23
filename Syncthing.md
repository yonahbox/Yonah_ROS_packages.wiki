# Syncthing

## About

With multiple aircrafts, we decided to store all the information about every device into an [identifiers](Identifiers) file. We also needed a way to keep the file updated across all the devices so that they could all comunicate with each other if needed. We decided to use [syncthing](https://syncthing.net/) to keep all our files updated. syncthing is a peer to peer file synchronization software that will keep the files synchronized without requiring a central server to store all the information. Once a file has been changed, it will automatically share it with the other devices

## Our use

Syncthing makes the `$HOME/Sync` during installation and uses it as its default folder. We place the identifiers file and our waypoint files inside to share these files with other devices. As syncthing shares the files automatically, we just need to save the file and the rest will be handled by syncthing

### Potential Caveats

One possible issue with the automatic syncing is that while an aircraft is in the air, someone might make an erroneous edit to the waypoints or identifiers files. This could cause issues as the aircraft may read the wrong waypoint during its next hop or try communicating with the wrong GCS. Our solution was to pause syncthing on the aircraft once it has been armed.

When syncthing is paused, it stops all communication with its peers, preventing any further file syncing.

syncthing currently does not resume once the mission has ended

## syncthing class

This class acts the interface with the syncthing [REST API](https://docs.syncthing.net/dev/rest.html). The REST API requires an api key stored in `$HOME/.config/syncthing/config.xml`. This api key is extracted when the class is initialized.

The `pause` and `resume` methods simply pause and resume the local syncthing instance runnning on the device. 

### Getting current devices

The `get_devices` function returns a list of syncthing device ids that have already been added to the local syncthing account

### Adding new devices

Syncthing does not have a default API method to add new devices and folders. To get around this, the `add_device` function gets the current configuration, edits it and sends it back with the new device and folder information in it. 

### Getting status

The `check_paused` function returns a boolean indicating whether syncthing is currently paused or not. It returns `True` if syncthing is paused and `False` when it is not.

## syncthing_node

This node handles the interaction between the syncthing class and the rest of our ROS system. It also keeps track of any changes made to the local files by syncthing and announces these changes in case any other node has to refresh the files.

### ROS services

the syncthing node currently offers the `syncthing/get/status` service of type [GetStatus](#GetStatus). This can be used to check if syncthing is currently paused.

#### GetStatus

This service type has no input parameters and returns a `bool` named `status` to indicate if syncthing is paused

### ROS topics
 - [ogc/files/syncthing](#interacting-with-syncthing)
 - [ogc/files/modified](#keeping-track-of-changes)
 - [ogc/files/conflict](#in-case-of-conflicts)

#### interacting with syncthing
The node listens on the `ogc/files/syncthing` topic for any commands for syncthing. Currently only `pause` and `resume` are in use

#### Keeping track of changes

[inotify](https://pypi.org/project/inotify/) is used to know if a local copy of the file has been changed by syncthing. inotify is a tool used to watch for changes made to the filesystem.

If a file changes name from `.syncthing.<filename>.tmp` to `<filename>`, it is recognized as a change made by syncthing. The `<filename>` is then published to `ogc/files/modified` to inform all other nodes that a file has been changed in case they need to update themselves with the new files.

#### In case of conflicts

File conflicts can happen if a single file is updated at the same time by two devices. If a file conflict happens, syncthing saves both versions of the file with one of them in the form `<filename>.sync-conflict-<date>-<time>-<modifier device id>.<ext>`. If such a file is identified, `<filename>.<ext>` will be published to the `ogc/files/conflict` topic.

This was made with the intention of informing a user of the existence of the conflict through rqt.
