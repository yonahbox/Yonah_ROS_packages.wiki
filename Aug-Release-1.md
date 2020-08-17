# Yonah Ops Ground Control (OGC) beta showcase: Part 1

In our previous post, we provided an overview of our Ops Ground Control architecture. Today, we will go through the workings of the triple-redundant link system in greater detail.

# Triple-redundant link system

As mentioned previously, one of the requirements of Yonah's OGC was to provide **reliable, long-range communication** that can operate in rural conditions. Could it survive without Internet? Or worse still, when cellular coverage is intermittent? Our design had to accomodate for such scenarios.

We settled on the following three links:

**Telegram**: Handles communication over cellular data, using the Telegram API. This is the primary, low-latency link of the system when there is internet access

**SMS**: Handles communication over SMS. This serves as a medium-latency backup when internet access is down.

**SBD**: Handles communication via Iridium Short-Burst-Data (SBD) Satellite Telemetry. This is a high-latency backup when _both_ internet and cellular connection are down.

## Telegram

The ideal communication link would be low latency and low cost. We decided to use telegram as our backend for this link as it was free and open source. Considering the popularity of telegram as a platform we could also count on its reliability. While playing around with the API, we found that telegram could also be a lot more flexible than regular SMS. We no longer had a character limit, could send files and sending too many messages while testing no longer has a cost (I apologize to the people I spammed while testing this link). 

### The start of the journey

The first issue we had to tackle was deciding how to identfiy our various accounts. Telegram internally uses its own `user_id` or `chat_id`. This was not easy to find without diving into the code so we decided to use phone numbers to identify the devices. This meant we could use the same information for both SMS and telegram links.

Just using phone numbers was not that easy unfortunately. we need the aforementioned `user_id` to actually send a message to another account. The first challenge was getting the `user_id`. In the early days of this work, the link initialization was convoluted. There were no guarantees for the link to start up properly because it depended on too many factors. Here is a short description of how the link started up

1. link starts
2. Get the 10 most recent chats
3. Get details about each chat
4. If chat is a private conversation, check the phone number of the account
5. If phone number matches, get the `user_id` and finish initialization
6. Otherwise go to step 2

There were obviously many issues with the way this worked. If the phone number we want to talk to was not within the first 10 chats, the link would just not start up. If there are no prior converstation between the two numbers, the link would not start up. If the phone number was hidden because of the other ends privacy settings, the link would not start up.

### How can we improve the terrible first version

The first step to improve this behaviour was to search the accounts contacts instead of the chats. Searching the contacts meant we did not need to care about the receiving ends privacy settings (if the phone number is stored in the contacts). This still needs the phone number to be added to the contacts in the first place. The next step was to add numbers to the contacts if it was not already there. 

These changes already fixed majority of the problems with the first telegram link, but it still needed to query telegram everytime it started up. Initially there was no way around this but when I was working on [identifiers](https://github.com/yonahbox/Yonah_ROS_packages/wiki/Identifiers). I now had a more permanent method of storing and accessing link related data. Storing the `user_id` into the identifiers file meant the link no longer had to query telegram everytime it started unless it needed to. We will be talking more about identifiers in part 3 of this series.

### The end of the journey

The current setup is that the identifiers node will check which phone numbers do not have an associated `user_id` available and request telegram for these numbers. As a result, the link is now guaranteed to start and it does so much faster than before. 

There were just two instances during this journey when I was pleasantly surprised by how fast the link worked. The first was our first test for the link where the messages were received almost instanteously and the second was how fast the link started after implementing all the above changes. This was also the only time I removed so much code without feeling like I am removing features.

Despite all the benefits telegram offers, there was still one major disadvantage that we had to account for. Telegram reqiured cellular connection to work. In our testing the messages were sent almost instantaneously but the actual conditions can be expected to be much much worse than our testing conditions and so we still needed other links to make sure we can communicate

## SMS

SMS is the second line of defense in our triple-redundant link system. Short Message Service is globally available albeit slowly being phased out by internet based messaging services such as telegram, whatsapp and the likes. Despite this, it is still reliable and has a low enough latency to serve as our backup in the event that our Telegram link fails. The router which we are using, the [Teltonika RUT955](https://teltonika-networks.com/product/rut955/) was chosen in part due to its ability to send short messages out without any need for another device, and it can be done through a command line interface instead of a web ui. While we already had a link which used cellular data, the first iteration did not make use of telegram and was less accessible, which led to the development of the SMS node to allow operators to even send commands to the aircraft without the GCS. 

### Slow, but secure

The very first version of this link used the python 'subprocess' function, which is able to execute command line actions from within the code. This allowed us to securely enter the router's operating system via SSH and send messages. However there were some problems that surfaced with this iteration. 

1. The router's SMS management system appended new messages to the list instead of being pushed up to the top, which meant that given that it can only store 30 messages, message numbers may change once the 31st message is received and the first message is deleted, shifting all the messages 1 number up. 

    We found this to be inconvenient as there would always need to be checks for the largest message number with a message. Instead, we decided to always work on an empty message list. Since messages will be time sensitive (we don't want to receive outdated commands and still execute them), we would delete messages once they are read so that the first message will always be the newest message. 

2. Another problem was that subprocess was not able to keep the SSH session alive, ending it once the line of code has been executed. This caused the initialisatoin of the node to be slow, as we had to iteratively delete all messages in the storage after the plane has started up in order to start on a clean slate. Each delete command would require an SSH connection to be established with the router and then delete the message, taking roughly 1 second each. This means that for 30 seconds after startup, we are just waiting for the messages to be deleted before being able to properly receive messages. 

### Fast and secure

After actually using the subprocess method in the field(live testing) and waiting patiently through the 30 seconds for the node to initialise, we decided to make the switch to [paramiko](http://docs.paramiko.org/en/stable/), a python library for SSH functions which we used in [RFF](https://github.com/yonahbox/Yonah_ROS_packages/wiki/RFF) development. Paramiko is able to securely open a SSH session into the router and keep the session open until we are finished with all the commands that we need to execute. We realised that this could potentially reduce the amount of time taken for each command to be executed on the RUT955 as time is saved on establishing the connection each time. We managed to 'upgrade' the SMS link to use paramiko and observed a huge decrease in the amount of time taken for the node to start up. 

One thing about both the links so far is that they both require a connection to a cell tower, and therefore require the router to be working in order to function properly. There is a need for a third method in the event that the router fails, or the plane has flown into an area with low cellular coverage. This leads us to the final link, the SBD link. 

## SBD

Iridium Short-Burst-Data. The final line of defense, when all other forms of communication have broken down. The SBD link takes advantage of Iridium's global satellite network to offer truly global communication even in regions without cellular coverage.

![Iridium](https://storage.googleapis.com/stateless-gigaom-com/2012/08/iridium_global_network-600x600.jpeg)

In our setup, we chose the [Rockblock 9603](https://www.rock7.com/products/rockblock-9603-compact-plug-play-satellite-transmitter) satellite modem, which was recommended by other projects such as [SPL Global Telemetry](https://discuss.ardupilot.org/t/global-satellite-telemetry-for-ardupilot/18452) and [PX4](https://docs.px4.io/v1.9.0/en/advanced_features/satcom_roadblock.html).

![Rockblock 9603](images/ogc/development/sbd-link/9603.jpeg)

With its small form factor, relatively low cost (compared to other satellite modems!) and ease of operation, it is not difficult to see why the 9603 is so popular among hobbyists. Most satellite modems in the market were designed for large scale, industrial usage - they were too bulky to be fitted on our drones, had minimum-order-quantities (MOQs) running into the hundreds, and their APIs were closed-source. Rock Seven's solution was one of the few that catered to hobby and R&D purposes.

The Rockblock 9603 modem uses the Iridium Short-Burst-Data technology provided by Rock Seven Mobile Services. Interaction with the modem is done using AT commands.

The documentation for our SBD package can be found [here](https://github.com/yonahbox/Yonah_ROS_packages/wiki/SBD-Link). In short, we employed 2 different methods of communication:

1. Communication between an aircraft-based Rockblock and our web-hosting solution. Lower latency, and used when there is ground-based internet connection
2. Communication between and aircraft-based Rockblock and GCS-based Rockblock. Higher latency than Method 1, and used when there is no ground-based internet connection.

To accomodate these asynchronous communication methods, our SBD package is split into two nodes; an air node and a ground node.

### Makersnake's pyRockblock

While figuring out how to integrate the Rockblock into our system, we came across this excellent tutorial by [Makersnake](http://makersnake.com/rockblock/), alongside his [pyRockblock module](https://github.com/MakerSnake/pyRockBlock). His work proved to be of enormous help to our development, as it handled the nitty-gritty of interfacing with the Rockblock through AT commands, allowing us to focus on our "higher-level" logic.

Nevertheless, we did have to modify certain parts of the module before integrating it, for example:

1. Converting the code to Python 3
2. Figuring out how to pack the data in binary format before sending it to the modem
3. Implementing a messaging service between two Rockblocks

In particular, the 2nd and 3rd point proved to be a real pain, as elaborated below.

### Sending binary-compressed data between two Rockblocks

There were instructions on [how to binary-pack the data](https://learn.adafruit.com/using-the-rockblock-iridium-modem?view=all#packing-data-in-python-3059024-11). There were also instructions on how to [send plaintext messages between two Rockblocks](https://docs.rockblock.rock7.com/docs/messaging-between-rockblocks). But how about sending _binary-compressed data between two Rockblocks_? That was something that took us a long time to decipher.

There were simple instructions on Rock Seven's documentation on how this should be done:

>**Binary Message Prerequisites**
>
>In the binary message that will be streamed, it is mandatory to include:
>
>* The RB prefix ("5242" in Hex)
>* The exact serial number of the unit (ex. if "1234" then "0004d2" in Hex)
>* The message body (ex. if "Hello" then "48656c6c6f" in Hex)

But what would have made our lives easier were concrete examples on how to implement this. Searching around on Github revealed insufficient data; most projects simply circumvented the problem by sending data in plaintext. This wasn't an option for us; we needed to compress our data to save money! (Rock Seven charges one credit for every 50 bytes transferred).

Eventually, we deciphered this mystery (you can see our implementation on [Github](https://github.com/yonahbox/Yonah_ROS_packages/blob/dev-ay1920sem1/ogc_ws/src/sbd/scripts/rockBlock.py#L195)); when sending binary data between Rockblocks, the key was that the receipient's serial number **had to be packed into 3 bytes, in big endian format**. Heads-up if you are implementing such a solution for your own projects!

### Balancing between latency and cost

Another thing we realized was that _every Iridium mailbox check, regardless of whether any data was transferred or not, would cost at least one credit_. This meant that we could not indiscriminately poll the Iridium service around the clock to check for messages (like what was done in the SMS link), else there would be massive cost overruns. Rock Seven's customer service even warned us against setting too low a latency when we enquired about it!

[Ring Alerts](https://docs.rockblock.rock7.com/docs/ring-alerts) were a possibility, except that they were viable only if the Rockblock was in the **last known location detected by the Iridium constellation**. For a modem mounted on a drone zipping through the air at 100km/h, this did not seem like a very safe bet...

The method we settled upon was designed to balance between cost and latency; the system would periodically conduct Iridium mailbox checks to check for incoming messages, as well as deliver any queued outgoing messages. We recommend setting the time interval to anywhere between 5 - 10 minutes to balance between cost and latency.

# Moving forward

Improvements to links:

* Intelligent link-switching not implemented yet

Throughout the development of our link system, we have been fortunate to receive much help from the following:

1. The [Tdlib API developers](https://github.com/tdlib/td)
2. Teltonika's well documented [wiki](https://wiki.teltonika-networks.com/view/Gsmctl_commands)
3. [Makersnake](https://github.com/MakerSnake/pyRockBlock) for his excellent tutorial and pyRockblock module
4. Rock Seven customer services for their prompt assistance when we needed it. Those guys are quite helpful and responsive!