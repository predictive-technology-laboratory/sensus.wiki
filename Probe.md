Each Probe collects data of a particular type from the device. Sensus contains Probes for many of the hardware sensors present on many smartphones. Sensus also contains Probes that can prompt the user for information, which the user supplies via speech or textual input. There are two high-level Probe types, differentiated with respect to how they collect data:

1. [[Polling Probe]]:  These Probes are triggered at regular intervals. When triggered, these Probes wake up, ask the device (and perhaps the user) for some type of information, and store the resulting information in their data cache.
1. [[Listening Probe]]:  These Probes are triggered by a change in state within the underlying device. For example, when an accelerometer reading is emitted the [[Accelerometer Probe]] is provided with information about device movement in each direction. Listening Probes are not active at any time other than when activated by such a state change.

# Configuration
All Probes (whether [[Polling|Polling Probe]] or [[Listening|Listening Probe]]) define the following parameters:

* `Enabled`:  Whether the probe is enabled.
* `Store Data`:  Whether the Probe should store the data it collects. This might be turned off if the Probe is used to trigger [[scripts|Script Probe]] but the probed data are not needed.
* `Run Local Commit On Store`:  Whether the Probe should run a local commit cycle each time the Probe generates data.
* `Max Chart Data Count`:  How much data to save from the probe for the purpose of [[charting|Viewing Probe Data]].

# Data and Anonymization
All Probes (whether [[Polling|Polling Probe]] or [[Listening|Listening Probe]]) generate data with the following fields and [[anonymizers|Privacy and Anonymization#anonymization]]:

* `Device ID`:  An identifier that is unique to the particular device running Sensus. Anonymizers:  `Omit` and `Hash`.
* `Timestamp`:  Date and time at which a data element from the Probe was read. Anonymizers:  `Omit` and `Anonymous Timeline`.

# Current Sensus Probes
Sensus defines the following Probes, with platform availability indicated in parentheses (all listed probes are implemented -- links might be missing only because we haven't had time to add the associated pages to this wiki). Each device manufacturer (e.g., Apple, Motorola, Samsung, etc.) is responsible for implementing the hardware/software aspects of each sensor; thus, availability and reliability of these Probes will depend on the device being used.

Privacy and anonymization are described [[here|Privacy and Anonymization]].

## Apps
* [[Facebook data|Facebook Probe]] (Android, iOS)

## Communication
* [[Phone calls|Telephony Probe]] (Android)
* [[Text messages|Text Messages Probe]] (Android)

## Network
* [[Bluetooth proximity|Bluetooth Probe]] (Android)
* [[Cell tower|Cell Tower Probe]] (Android)
* [[WLAN access point|WLAN Probe]] (Android, iOS)

## Environment
* [[Light level|Light Probe]] (Android)
* [[Sound level|Sound Probe]] (Android, iOS)

## Device
* [[Battery level|Battery Probe]] (Android, iOS)
* [[Screen on/off|Screen Probe]] (Android)

## Location and Movement
* [[Acceleration|Accelerometer Probe]] (Android, iOS)
* [[Altitude|Altitude Probe]] (Android, iOS)
* [[Compass heading|Compass Probe]] (Android, iOS)
* [[Estimote beacons|Estimote Beacon Probe]] (Android, iOS)
* [[Location|Location Probe]] (Android, iOS)
* [[Points of interest proximity|Points of Interest Proximity Probe]] (Android, iOS)
* [[Speed|Speed Probe]] (Android, iOS)
* [[Physical proximity to other devices running Sensus|Bluetooth Device Proximity Probe]] (Android, iOS)

## User Input
* [[Scripts (Surveys)|Script Probe]] (Android, iOS)

## [Microsoft Band](https://www.microsoft.com/microsoft-band/en-us)
* [[Accelerometer|Microsoft Band Accelerometer Probe]] (Android, iOS)
* [[Air pressure|Microsoft Band Air Pressure Probe]] (Android, iOS)
* [[Air temperature|Microsoft Band Air Temperature Probe]] (Android, iOS)
* [[Calories|Microsoft Band Calories Probe]] (Android, iOS)
* [[Distance|Microsoft Band Distance Probe]] (Android, iOS)
* [[Galvanic skin response|Microsoft Band Galvanic Skin Response Probe]] (Android, iOS)
* [[Gyroscope|Microsoft Band Gyroscope Probe]] (Android, iOS)
* [[Heart rate|Microsoft Band Heart Rate Probe]] (Android, iOS)
* [[Light|Microsoft Band Light Probe]] (Android, iOS)
* [[Pedometer|Microsoft Band Pedometer Probe]] (Android, iOS)
* [[R-R interval|Microsoft Band R-R Interval Probe]] (Android, iOS)
* [[Skin contact|Microsoft Band Contact Probe]] (Android, iOS)
* [[Skin temperature|Microsoft Band Skin Temperature Probe]] (Android, iOS)
* [[Step count|Microsoft Band Step Count Probe]] (Android, iOS)
* [[Ultraviolet light exposure|Microsoft Band Ultraviolet Light Exposure Probe]] (Android, iOS)