# Telegram link

## Introduction

This link communicates over the celluar network using telegram as its backend

Advantages of this link
* Low cost
* Low latency

Disadvantages
* needs cellular coverage

## Overview

This link uses the JSON interface for [TDLib](https://github.com/tdlib/td) to communicate using telegram. Th `Td` class contains all the required functions to interact with `TDLib`.

## Td

TDLib has a JSON interface that can be used with any language that is able to execute C functions. This link uses the `ctypes` library to call the tdlib functions. The `__init__` function takes care of preparing the interface between the python script and the C library. The class assumes that `libtdjson` is located in `/usr/local/bin` as that is where we install it in the system (More informtion in the yonah_scripts repo)

### TDLib interaction

As mentioned earlier, communication with tdlib takes place using JSON messages. The JSON messages have a specific format to be recognized by tdlib. Messages sent to tdlib need to be certain pre-defined [classes](https://core.telegram.org/tdlib/docs/classtd_1_1td__api_1_1_function.html). Each object needs to have a `@type` key with the name of the class as its value.

```
{
	"@type": <class name>
	...
}
```
An example for sending a text message:
```
{
	"@type": "sendMessage",
	"chat_id": <receivers telegram id>,
	"input_message_content": {
		"@type": "inputMessageText",
		"text": {
			"@type": "formattedText",
			"text": "Hello World!"
		}
	}
}
```

All messages received from tdlib will also have the `@type` key which can be checked to know the type of message received.

----
TDLib assigns each user a unique `user_id` which is needed to send messages to others. For private chats, `user_id` and `chat_id` are the same. The `user_id` can be obtained through several methods. 

 - calling `getChats()` will return a `chats` object containing a list of chat_ids. calling `getChat()` on these ids will return `chat` objects which contain the name of the users/groups that the user has in their chat list. calling `getUser()` on the chat_ids belonging to private chats will return `user` objects containing the `first_name`, `last_name`, `username` and `phone_number` (depending on privacy settings) of the user.
 - calling `getContacts()` will return a `users` object containing the user_ids of the numbers stored in contacts. `getUser()` can be called with these user_ids to get more details about the contact.

The telegram link works by adding numbers given in the identifiers file (see identifiers section) to the contacts and then searching the contacts to get the user_id. The user_id is then stored in the identifiers file as well to avoid checking the contacts everytime.

Due to the nature of the telegram link, its initialization is co-dependent on the `identifiers_server` node. The following diagram should explain the relationship


![telegram identifiers init relationship](images/ogc/development/telegram/telegram_identifiers_init_flow.png)

### Functions
The functions in the `Td` class are just wrappers to make it easier to interact with tdlib. A short description of what each function does is included in the script itself as comments.

## Link

### ROS Parameters
The Telegram link expects one ROS parameter in order to work properly.

`tdlib_auth_dir` - location of the telegram client information 
 - This is made by calling the `tele_auth` script from the yonah_scripts repo
 - default location set in the launch file is `$HOME/.tdlib`

### ROS Services
The link requires the following services from the identifiers package in order to function properly
 - `identifiers/get/telegram_id` - get the telegram user_id of a valid id
 - `identifiers/add/telegram_id` - add a telegram user_id to the identifiers file
 - `identifiers/check/proper` - Check if a received message is from a valid sender

## Sending Messages
The link listens to 2 ROS topics to send messages, both topics expect a `LinkMessage` message.

### Sending text messages
Text messages can be sent by sending messages to the `ogc/to_telegram` topic. 

The message itself must in the `data` attribute of the `LinkMessage`. the `id` attribute must have a valid id from the identifiers file. 

When message is received in the topic, the telegram link will call the `identifiers/get/telegram_id` service to get the correct telegram user_id for that contact and send the message accordingly

### Sending files
The link listens to `ogc/to_telegram/file` to receive requests for sending files.

The `data` attribute must the path to the file realtive to the `$HOME/Sync` directory and the `id` attribute must have a valid id from the identifiers file

The telegram user_id is obtained from the `identifiers/get/telegram_id` service using the value from the `id` attribute.

The path to the file is also sent as a caption with the file.

## Adding contacts
The link listens to the `ogc/to_telegram/contact` for `ContactInfo` messages. the information received in this topic will be added to the telegram accounts contacts.

Currently only the identifiers node sends messages over this topic. The flow of events within telegram once a request to add contact is as follows

![telegram add contacts](images/ogc/development/telegram/get_telegram_id_for_identifiers.png)

## Receiving messages

The Td class has a `receive` method that will receive all messages from TDLib. The returned classes from all requests are also received here. The different message types are differentiated by their `@type` key. 

The `receive` method has some internal logic for some received messages before passing returning the contents of the message.
 - Some authorization related messages are handled when the link first starts
 - if it receives a `users` object, it will call `getUser` for each user_id in the message

The remaining messages are handled by the link.
* `user` object contains details about a certain user. In this link, the `user` object is only received as a result of calling `getContacts()`. So all the phone number and user_id are sent to the identifiers node to add to the identifiers file.
* The `updateNewMessage` object contains details about a new message
	* This also includes messages that you send so these are ignored along with messages sent before the link was brought up.
	* if a text message was received from a valid sender, the contents of the message are published in the `ogc/from_telegram` topic.
	* if a file is received from a valid sender, a request to download the file is sent and the file location is stored in the `file_locations` object.
* An `updateFile` object contains details about file download status. If the file has completed downloading, it will be moved to the appropriate location from the `file_locations` object.

![telegram download file](images/ogc/development/telegram/telegram_download_file.png)