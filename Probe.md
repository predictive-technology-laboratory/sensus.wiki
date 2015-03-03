A Probe collects data from the device. For example, Sensus contains Probes for many of the hardware sensors. Sensus also contains Probes that can prompt the user for information, which is supplied via speech or textual input. There are two high-level Probe types:

1. Polling Probe:  These Probes are triggered at regular intervals. When triggered, these Probes wake up, ask the device (and perhaps the user) for some type of information, and store the resulting information in their data cache.

2. Listening Probe:  These Probes are triggered by a change in state within the underlying device. For example, when a phone call is made, the [[TelephonyProbe]] is provided with information about the phone call. Listening Probes are not active at any time other than when activated by such a state change.

# Sensus Probes
Sensus defines the following Probes: