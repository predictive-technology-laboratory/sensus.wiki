Each Probe collects data of a particular type from the device. Sensus contains Probes for many of the hardware sensors present on many smartphones. Sensus also contains Probes that can prompt the user for information, which the user supplies via speech or textual input. There are two high-level Probe types, differentiated with respect to how they collect data:

1. Polling Probe:  These Probes are triggered at regular intervals. When triggered, these Probes wake up, ask the device (and perhaps the user) for some type of information, and store the resulting information in their data cache.

2. Listening Probe:  These Probes are triggered by a change in state within the underlying device. For example, when a phone call is made, the [[Telephony Probe]] is provided with information about the phone call. Listening Probes are not active at any time other than when activated by such a state change.

# Sensus Probes
Sensus defines the following Probes, with platform availability indicated in parentheses:
* Running applications (Android)
* Text messages (Android)
* Phone calls (Android)
* Bluetooth proximity (Android)
* Light level (Android)
* Sound level (Android, iOS)
* Battery level (Android, iOS)
* Screen on/off (Android, iOS)
* Altitude (Android, iOS)
* Point of interest proximity (Android, iOS)
* Compass heading (Android, iOS)
* Location (Android, iOS)
* Acceleration (Android, iOS)
* Speed (Android, iOS)
* Cell tower (Android)
* WLAN access point (Android, iOS)
* Interactive scripts (Android, iOS)
* Facebook data (Android, iOS)

Each device manufacturer (e.g., Apple, Motorola, Samsung, etc.) is responsible for implementing the hardware/software aspects of each sensor; thus, availability and reliability of these Probes will depend on the device being used. 

# Anonymization
Each Probe has controls for anonymizing the data it collects. The designer of the Protocol must decide whether and how to anonymize each piece of data returned by the probe. The following anonymization methods are available:

* Anonymous Timeline:  This anonymizer places timestamps on a timeline that is arbitrarily anchored at some starting time. Timestamps thus anonymized do not have any absolute meaning. They are only meaningful relative to each other.
* Double-Rounding Thousandths/Hundredths/Tenths/Ones/Tens/Hundreds:  Rounds numbers to the associated place.
* String Hash:  Computes a cryptographic, one-way hash of a string.
* Value Omitting:  Omits data value entirely.