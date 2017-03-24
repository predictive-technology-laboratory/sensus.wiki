Listening Probes are triggered by a change in state within the underlying device. For example, when an accelerometer reading is emitted the Accelerometer Probe is provided with information about device movement in each direction. Listening Probes are not active at any time other than when activated by such a state change.

# Configuration
In addition to the parameters defined for [[Probes|Probe#configuration]], Listening Probes define the following parameters:

* `Max Data / Second`:  The maximum number of times data will be recorded and stored in one second.
* `Keep Device Awake`:  This parameter only affects Android, and it determines whether or not to keep the device awake while listening for readings while Sensus is backgrounded. If turned on, readings will be delivered to Sensus in the backgrounded; however, more power will be consumed because the processor will not be allowed to sleep. If turned off, readings will be paused when Sensus is backgrounded. This will conserve power because the processor will be allowed to sleep, but readings will be delayed and possibly dropped entirely. When the device wakes up, some readings that were cached while asleep may be delivered in bulk to Sensus. This bulk delivery may not include all readings. 
