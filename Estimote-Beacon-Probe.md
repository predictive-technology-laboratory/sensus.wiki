Sensus uses [Estimote Proximity Beacons](http://estimote.com/#get-beacons) to track fine-grained locations. This Probe is available for Android and iOS and runs while the Sensus app is in the foreground and background.

# Configuration
In addition to the parameters defined for [[Listening Probes|Listening Probe#configuration]], the Estimote Beacon Probe defines the following parameters:

* `Beacons (One Per Line)`:  Beacon specifications in the format `identifier:uuid:major:minor` as defined [by Estimote](http://developer.estimote.com/ibeacon). If `identifier` is not specified then a random one will be generated. One such specification should be placed on each line.
* `Foreground Scan Period (Seconds)`:  How long to scan for beacons in range when Sensus is in the foreground. Only affects Android.
* `Foreground Wait Period (Seconds)`:  How long to wait between scans when Sensus is in the foreground. Only affects Android.
* `Background Scan Period (Seconds)`:  How long to scan for beacons in range when Sensus is in the background. Only affects Android.
* `Background Wait Period (Seconds)`:  How long to wait between scans when Sensus is in the background. Only affects Android.

# Data and Anonymization
In addition to what is defined for [[Listening Probes|Listening Probe#data-and-anonymization]], Estimote Beacon Probes generate data with the following fields and [[anonymizers|Privacy and Anonymization#anonymization]]:

* `Identifier`:  The name assigned to the beacon by the Protocol designer. Anonymizers:  None.
* `UUID`:  The beacon's UUID, assigned within the Estimote Cloud. Anonymizers:  None.
* `Major`:  The beacon's major number, assigned within the Estimote Cloud. Anonymizers:  None.
* `Minor`:  The beacon's minor number, assigned within the Estimote Cloud. Anonymizers:  None.
* `Entering`:  `true` if the device came within range of the beacon and `false` otherwise. Anonymizers:  None.