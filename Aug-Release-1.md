# Yonah Ops Ground Control (OGC) beta showcase: Part 1

In our previous post, we provided an overview of our Ops Ground Control architecture. Today, we will go through the workings of the triple-redundant link system in greater detail.

# Triple-redundant link system

As mentioned previously, one of the requirements of Yonah's OGC was to provide **reliable, long-range communication** that can operate in rural conditions. Could it survive without Internet? Or worse still, when cellular coverage is intermittent? Our design had to accomodate for such scenarios.

We settled on the following three links:

**Telegram**: Handles communication over cellular data, using the Telegram API. This is the primary, low-latency link of the system when there is internet access

**SMS**: Handles communication over SMS. This serves as a medium-latency backup when internet access is down.

**SBD**: Handles communication via Iridium Short-Burst-Data (SBD) Satellite Telemetry. This is a high-latency backup when _both_ internet and cellular connection are down.

# Details

## Telegram

(filled in by Rumesh)

## SMS

(filled in by HC)

## SBD

Iridium Short-Burst-Data. The final line of defense, when all other forms of communication have broken down. The SBD link takes advantage of Iridium's global satellite network to offer truly global communication even in regions without cellular coverage.

In our setup, we chose the [Rockblock 9603](https://www.rock7.com/products/rockblock-9603-compact-plug-play-satellite-transmitter) satellite modem, which was recommended by other projects such as [SPL Global Telemetry](https://discuss.ardupilot.org/t/global-satellite-telemetry-for-ardupilot/18452) and [PX4](https://docs.px4.io/v1.9.0/en/advanced_features/satcom_roadblock.html). With its small form factor, relatively low cost (compared to other satellite modems!) and ease of operation, it is not difficult to see why it is so popular among hobbyists. Most satellite modems in the market were designed for large scale, industrial usage - they were too bulky to be fitted on our drones, had minimum-order-quantities (MOQs) running into the hundreds, and their APIs were closed-source. Rock Seven's solution was one of the few that catered to hobby and R&D purposes.

The Rockblock 9603 modem uses the Iridium Short-Burst-Data technology provided by Rock Seven Mobile Services. Interaction with the modem is done using AT commands.

## Insights

(filled in by Rumesh, HC, YH. Add in our insights as bullet points)

## Moving forward

(filled in by Rumesh, HC, YH. Add in our insights as bullet points)