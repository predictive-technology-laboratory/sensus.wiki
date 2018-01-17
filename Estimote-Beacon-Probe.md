Sensus uses [Estimote Proximity Beacons](http://estimote.com/#get-beacons) to track fine-grained locations. This Probe is available for Android and iOS and runs while the Sensus app is in the foreground and background.

# Prerequisites
* You must purchase Proximity or Location beacons.
* The beacons must be configured within the [Estimote Cloud console](https://cloud.estimote.com) to have the following JSON attachment:
```
{ "attachment": { "sensus": "test" } }
```
More details are available [here](http://developer.estimote.com/proximity/android-tutorial).

# Configuration
In addition to the parameters defined for [[Listening Probes|Listening Probe#configuration]], the Estimote Beacon Probe defines the following parameters:

* `Estimote Cloud App Id`:  The App Id from the [Estimote Cloud console](https://cloud.estimote.com/#/apps) that is associated with the beacons to be tracked.
* `Estimote Cloud App Token`:  The App Token from the [Estimote Cloud console](https://cloud.estimote.com/#/apps) that is associated with the beacons to be tracked.
* Having entered the App Id and App Token, the list of beacons can be edited via the `Edit Beacons` button in the Estimote Beacon Probe configuration. Each beacon definition contains the following:
  * `Beacon Name`:  Name of the beacon, as specified in the attachment value.
  * `Proximity (Meters)`:  Number of meters desired for proximity.
  * `Event Name`:  Name to be given to the proximity event.

# Data and Anonymization
In addition to what is defined for [[Listening Probes|Listening Probe#data-and-anonymization]], Estimote Beacon Probes generate data with the following fields and [[anonymizers|Privacy and Anonymization#anonymization]]:

* `Beacon Name`:  The name assigned to the beacon by the Protocol designer.
* `Distance (Meters)`:  Proximity detection threshold specified above.  
* `Event Name`:  Name of the proximity event.