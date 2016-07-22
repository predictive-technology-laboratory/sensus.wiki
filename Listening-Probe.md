Listening Probes are triggered by a change in state within the underlying device. For example, when an accelerometer reading is emitted the Accelerometer Probe is provided with information about device movement in each direction. Listening Probes are not active at any time other than when activated by such a state change.

# Configuration
In addition to the parameters defined for [[Probes|Probe#configuration]], Listening Probes define the following parameters:

* `Max Data / Second`:  The maximum number of times data will be recorded and stored in one second.
* `Keep Device Awake`:  Whether or not to keep the device awake while listening in the background. If turned off, listening probes will stop taking readings when the device goes to sleep. This only affects Android, since iOS does not allow wake-locks.
