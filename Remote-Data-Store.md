A Remote Data Store periodically transfers data from the device's [[Local Data Store]] to a remote storage system (e.g., Amazon's Simple Storage Service). The job of the Remote Data Store is to ensure that data accumulated locally on the device are safely transferred off of the device before their accumulated size grows too large or they are corrupted, deleted, lost, etc. Sensus defines the following Remote Data Stores:

1. [[Amazon Simple Storage Service (S3) Remote Data Store]]:  This is Amazon's cloud infrastructure. In order to use this Remote Data Store, you must register for an Amazon Web Services (AWS) account and establish an S3 bucket.

1. [[Microsoft Azure Remote Data Store]]:  This is Microsoft's cloud infrastructure. In order to use this Remote Data Store, you must register for an Azure account and configure a mobile service backed by a SQL database.

1. [[Console Remote Data Store]]:  All data accumulated in the [[Local Data Store]] are simply written to the logging console. This is used for debugging purposes and is not recommended for practical Sensus deployments since it provides no means of moving the data off of the device.

# Sensus Configuration
In addition to the parameters defined for [[Data Stores|Data Store]], Remote Data Stores define the following parameters:

* `Require WiFi`:  Whether to require a WiFi connection when uploading data. If this is turned off, substantial data charges might result since data will be transferred over the cellular network if WiFi is not available.

* `Require Charging`:  Whether to require external power when uploading data.