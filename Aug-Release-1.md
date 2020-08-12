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

(filled in by YH)

## Insights

(filled in by Rumesh, HC, YH. Add in our insights as bullet points)

## Moving forward

(filled in by Rumesh, HC, YH. Add in our insights as bullet points)