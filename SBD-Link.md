# Introduction

This is the link which communicates over Iridium Short-Burst-Data (SBD) Satellite Telemetry.

The SBD Link capitalizes on Iridium's global coverage to allow communication from anywhere across the globe. It is designed to allow communication in regions without cellular coverage.

The main drawbacks of the SBD Link are:

* High cost: Each message costs an average of 0.1 GBP (or 0.13 USD)
* High latency: Connections to the Iridium constellation can fail for a variety of reasons, resulting in a practical latency of 3 - 5 minutes between each successful message

Because of this, the SBD link should not be relied on as a reliable, low latency link (that job goes to the Telegram and SMS links). Instead, it is a last-resort link in extreme circumstances (e.g. when cellular connection is lost)

# Overview

# Code architecture

## Sending a message

## Receiving a message

# Misc