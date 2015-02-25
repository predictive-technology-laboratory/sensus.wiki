A Remote Data Store periodically transfers data from the device's non-volatile storage to a remote storage system (e.g., Amazon's Simple Storage Service). The job of the Remote Data Store is to ensure that data accumulated within the [[Local Data Store]] is safely transferred off of the device before it grows too large. Sensus defines the following Remote Data Stores:

1. [[Azure Remote Data Store]]:  This is Microsoft's cloud compute infrastructure. In order to use this Remote Data Store, you must register for an Azure account and configure a mobile service backed by a SQL database.

1. [[Amazon Simple Storage Service (S3) Remote Data Store]]:  This is Amazon's cloud storage system. In order to use this Remote Data Store, you must register for an Amazon Web Services (AWS) account and establish an S3 bucket.

1. [[Console Remote Data Store]]:  All data accumulated in the [[Local Data Store]] is simply written to the logging console. This is used for debugging purposes and is not recommended for practical Sensus deployments since it provides no means of moving the data off of the device.