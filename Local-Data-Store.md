A Local Data Store periodically transfers data from running Probes' in-memory storage to the device's non-volatile storage (e.g., a flat file). The job of the Local Data Store is to ensure that data coming off the Probes is not lost if, for example, the device is powered off or Sensus crashes. Sensus defines the following Local Data Stores:

1. [[File Local Data Store]]:  All data coming off the probes is stored in a plain-text file.

2. [[RAM Local Data Store]]:  All data coming off the probes is stored in RAM. This is used for debugging purposes and is not recommended for practical Sensus deployments since it is a volatile storage mechanism.

All Local Data Stores share the following parameters (see the above links for parameters specific to each type of Local Data Store):

* `Name`:  Descriptive name for the data store.

* `Commit Delay`:  How long to pause between each commit operation (milliseconds).

* `Upload to Remote`:  Whether or not to upload data to the [[Remote Data Store]].