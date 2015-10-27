Each Probe collects data of a particular type from the device. Sensus contains Probes for many of the hardware sensors present on many smartphones. Sensus also contains Probes that can prompt the user for information, which the user supplies via speech or textual input. There are two high-level Probe types, differentiated with respect to how they collect data:

1. [[Polling Probe]]:  These Probes are triggered at regular intervals. When triggered, these Probes wake up, ask the device (and perhaps the user) for some type of information, and store the resulting information in their data cache.
1. [[Listening Probe]]:  These Probes are triggered by a change in state within the underlying device. For example, when an accelerometer reading is emitted the [[Accelerometer Probe]] is provided with information about device movement in each direction. Listening Probes are not active at any time other than when activated by such a state change.

# Configuration
All Probes (whether [[Polling|Polling Probe]] or [[Listening|Listening Probe]]) define the following parameters:

* `Enabled`:  Whether the probe is enabled.
* `Store Data`:  Whether the Probe should store the data it collects. This might be turned off if the Probe is used to trigger [[scripts|Script Probe]] but the probed data are not needed.

# Anonymization
All Probes (whether [[Polling|Polling Probe]] or [[Listening|Listening Probe]]) define the following fields and [[anonymizers|Privacy and Anonymization#anonymization]]:

* `Device ID`:  An identifier that is unique to the particular device running Sensus. Anonymizers:  `Omit` and `Hash`.
* `Timestamp`:  Date and time at which a data element from the Probe was read. Anonymizers:  `Omit` and `Anonymous Timeline`.

# Current Sensus Probes
Sensus defines the following Probes, with platform availability indicated in parentheses (all listed probes are implemented -- links might be missing only because we haven't had time to add the associated pages to this wiki).

* [[Facebook data|Facebook Probe]] (Android, iOS)
* [[Running applications|Running Applications Probe]] (Android)
* [[Text messages|Text Messages Probe]] (Android)
* [[Phone calls|Telephony Probe]] (Android, iOS)
* [[Bluetooth proximity|Bluetooth Probe]] (Android)
* [[Light level|Light Probe]] (Android)
* [[Sound level|Sound Probe]] (Android, iOS)
* [[Battery level|Battery Probe]] (Android, iOS)
* [[Screen on/off|Screen Probe]] (Android, iOS)
* [[Altitude|Altitude Probe]] (Android, iOS)
* [[Points of interest proximity|Points of Interest Proximity Probe]] (Android, iOS)
* [[Compass heading|Compass Probe]] (Android, iOS)
* [[Location|Location Probe]] (Android, iOS)
* [[Acceleration|Acceleration Probe]] (Android, iOS)
* [[Speed|Speed Probe]] (Android, iOS)
* [[Cell tower|Cell Tower Probe]] (Android)
* [[WLAN access point|WLAN Probe]] (Android, iOS)
* [[Interactive scripts|Script Probe]] (Android, iOS)

Each device manufacturer (e.g., Apple, Motorola, Samsung, etc.) is responsible for implementing the hardware/software aspects of each sensor; thus, availability and reliability of these Probes will depend on the device being used.

Privacy and anonymization are described [[here|Privacy and Anonymization]].

