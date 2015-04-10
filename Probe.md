Each Probe collects data of a particular type from the device. Sensus contains Probes for many of the hardware sensors present on many smartphones. Sensus also contains Probes that can prompt the user for information, which the user supplies via speech or textual input. There are two high-level Probe types, differentiated with respect to how they collect data:

1. Polling Probe:  These Probes are triggered at regular intervals. When triggered, these Probes wake up, ask the device (and perhaps the user) for some type of information, and store the resulting information in their data cache.

2. Listening Probe:  These Probes are triggered by a change in state within the underlying device. For example, when a phone call is made, the [[Telephony Probe|TelephonyProbe]] is provided with information about the phone call. Listening Probes are not active at any time other than when activated by such a state change.

# Sensus Probes
Sensus defines the following Probes, with platform availability indicated in parentheses -- (A)ndroid, (i)OS, and (W)indows Phone:
* Running applications (A)
* Text messages (A)
* Phone calls (A)
* Bluetooth proximity (A)
* Light level (A)
* Sound level (A)
* Battery level (A)
* Screen on/off (A)
* Altitude (A)
* Compass heading (A)
* Location (A)
* Acceleration (A)
* Speed (A)
* Cell tower (A)
* WLAN access point (A)
* Interactive scripts (A)

Availability and reliability of these Probes will depend on the device being used.

# Anonymization