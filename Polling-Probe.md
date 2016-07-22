Polling Probes are triggered at regular intervals. When triggered, Polling Probes wake up, ask the device (and perhaps the user) for some type of information, and store the resulting information in their data cache.

# Configuration
In addition to the parameters defined for [[Probes|Probe#configuration]], Polling Probes define the following parameters:

* `Sleep Duration (MS)`:  How long to sleep (become inactive) between successive polling operations.
* `Timeout (Mins.)`:  How long the probe has to complete a single poll operation before being cancelled.
