# Yonah Ops Ground Control (OGC) beta showcase: Part 1

In our previous post, we provided an overview of our Ops Ground Control architecture. Today, we will go through the workings of the triple-redundant link system in greater detail.

# Triple-redundant link system

As mentioned previously, one of the requirements of Yonah's OGC was to provide **reliable, long-range communication** that can operate in rural conditions. Could it survive without Internet? Or worse still, when cellular coverage is intermittent? Our design had to accomodate for such scenarios.

We settled on the following three links:

**Telegram**: Handles communication over cellular data, using the Telegram API. This is the primary, low-latency link of the system when there is internet access

**SMS**: Handles communication over SMS. This serves as a medium-latency backup when internet access is down.

**SBD**: Handles communication via Iridium Short-Burst-Data (SBD) Satellite Telemetry. This is a high-latency backup when _both_ internet and cellular connection are down.

## Telegram

(filled in by Rumesh)

## SMS

(filled in by HC)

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

Nevertheless, we did have to modify certain parts of the module before integrating it into our packages, for example:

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

(filled in by Rumesh, HC, YH. Add in our insights as bullet points)