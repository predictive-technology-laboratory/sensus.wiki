A Local Data Store accumulates probed data in an internal memory-based store. Periodically, the Local Data Store transfers these data to the device's non-volatile storage system (e.g., a flat file). The job of the Local Data Store is to ensure that data coming off the Probes is not lost if, for example, the device is powered off or Sensus crashes. Sensus defines the following Local Data Stores:

1. [[File Local Data Store]]:  All data coming off the probes are stored in a plain-text file.
1. [[RAM Local Data Store]]:  All data coming off the probes are stored in RAM. This is useful for debugging purposes and is not recommended for practical Sensus deployments since it is a volatile storage mechanism.

# Configuration
In addition to the parameters defined for [[Data Stores|Data Store]], Local Data Stores define the following parameters:

* `Upload to Remote`:  Whether or not to upload data to the [[Remote Data Store]] associated with the [[Protocol]]. If this is turned off, then data will accumulate in the Local Data Store and will never be transferred to a remote server. The data can still be manually transferred off of the device.