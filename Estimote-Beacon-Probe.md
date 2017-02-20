Sensus uses [Estimote Proximity Beacons](http://estimote.com/#get-beacons) to track fine-grained locations. This Probe is available for Android and iOS and runs while the Sensus app is in the foreground and background.

# Data and Anonymization
In addition to what is defined for [[Listening Probes|Listening Probe#data-and-anonymization]], Estimote Beacon Probes generate data with the following fields and [[anonymizers|Privacy and Anonymization#anonymization]]:

* `Identifier`:  The name assigned to the beacon by the Protocol designer. Anonymizers:  None.
* `UUID`:  The beacon's UUID, assigned within the Estimote Cloud. Anonymizers:  None.
* `Major`:  The beacon's major number, assigned within the Estimote Cloud. Anonymizers:  None.
* `Minor`:  The beacon's minor number, assigned within the Estimote Cloud. Anonymizers:  None.
* `Entering`:  `true` if the device came within range of the beacon and `false` otherwise. Anonymizers:  None.