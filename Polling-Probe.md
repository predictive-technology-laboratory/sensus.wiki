Polling Probes are triggered at regular intervals.* When triggered, Polling Probes ask the device (and perhaps the user) for some type of information and store the resulting information in the [[Local Data Store]].

# Configuration
In addition to the parameters defined for [[Probes|Probe#configuration]], Polling Probes define the following parameters:

* `Sleep Duration (MS)`:  How long to sleep (become inactive) between successive polling operations.
* `Timeout (Mins.)`:  How long the probe has to complete a single poll operation before being cancelled.

# *Android versus iOS Behavior
On Android, all Polling Probes are able to periodically wake up in the background, take a reading, and allow the system to go back to sleep. The Android operating system will occasionally delay the wake-up signal in order to batch wake-ups and thereby conserve energy; however, this delay is usually only 5-10 seconds. So, if you configure a Polling Probe to poll every 60 seconds, you may see actual polling delays of 65-70 seconds and maybe even more. This is by design within Android and cannot be changed.

Polling in iOS is much less reliable. By design, iOS apps cannot perform processing in the background, with the exception of [[GPS location listening|Location Probe]]. All other processing within Sensus must be halted when the user backgrounds the app. Furthermore, Sensus cannot wake itself up from the background in order to execute polling operations. Thus, Sensus has no reliable mechanism to support polling-style operations. Sensus does its best to support Polling Probes by scheduling notifications to appear when polling operations (e.g., taking a GPS reading) should execute. This relies on the user to open the notification from the tray and bring Sensus to the foreground so that the polling operation can execute. Of course, the user might not see the notification or might choose not to open it. The polling operation will not be executed in such cases. You should assume that Polling Probes will not produce data reliably on iOS.