Each Probe collects data of a particular type from the device. Sensus contains Probes for many of the hardware sensors present on many smartphones. Sensus also contains Probes that can prompt the user for information, which the user supplies via speech or textual input. There are two high-level Probe types, differentiated with respect to how they collect data:

1. Polling Probe:  These Probes are triggered at regular intervals. When triggered, these Probes wake up, ask the device (and perhaps the user) for some type of information, and store the resulting information in their data cache.

2. Listening Probe:  These Probes are triggered by a change in state within the underlying device. For example, when a phone call is made, the [[Telephony Probe]] is provided with information about the phone call. Listening Probes are not active at any time other than when activated by such a state change.

# Sensus Probes
Sensus defines the following Probes, with platform availability indicated in parentheses -- (A)ndroid, (i)OS, and (W)indows Phone:
* Running applications (A)
* Text messages (A)
* Phone calls (A)
* Bluetooth proximity (A)
* Light level (A)
* Sound level (A / i)
* Battery level (A / i)
* Screen on/off (A)
* Altitude (A)
* Compass heading (A / i)
* Location (A / i)
* Acceleration (A / i)
* Speed (A / i)
* Cell tower (A)
* WLAN access point (A / i)
* Interactive scripts (A / i)
* Facebook data (A / i)

Each device manufacturer (e.g., Apple, Motorola, Samsung, etc.) is responsible for implementing the hardware/software aspects of each sensor; thus, availability and reliability of these Probes will depend on the device being used. 

# Anonymization

Sensus provides anonymization controls on a per-probe basis. For example, the [[Location Probe]] emits latitude-longitude coordinates. Each of these values can be anonymized by rounding off decimal places, thereby reducing the precision of the coordinates. For example, 73.438373758 degrees west longitude might become 73.43 degrees, resulting in a precision reduction of approximately 0.72 kilometers.