Data Stores play an integral part in the Sensus system. They are the storage location for data that come off of Sensus [[Probes|Probe]]. Sensus defines the following Data Store types:

* [[Local Data Store]]:  Periodically transfers data from running Probes' in-memory storage to the device's non-volatile storage (e.g., a flat file).
* [[Remote Data Store]]:  Periodically transfers data from the device's Local Data Store to a remote storage system (e.g., Amazon's Simple Storage Service).

# Configuration
All Data Stores (whether [[Local|Local Data Store]] or [[Remote|Remote Data Store]]) define the following parameters:

* `Name`:  Descriptive name for the data store.
* `Commit Delay (MS)`:  How long to pause between each commit operation (milliseconds).
* `Commit Timeout (Mins.):` How many minutes the data store has to complete the commit operation before being cancelled.