The Microsoft Azure Remote Data Store allows Sensus to upload data from the device to Microsoft's Azure cloud infrastructure. In order to use this Remote Data Store, you must register for an Azure account and configure a mobile service backed by a SQL database. In addition, you must create a table for each of the Sensus data types you wish to store. Each table should have the same name as the data type being stored. For example, you should create a table named `SmsDatum` to store text message data from Sensus. As far as we can tell, there is not an easy way to create multiple tables. Furthermore, we've found Azure to be slower than [[Amazon S3|Amazon Simple Storage Service (S3) Remote Data Store]], making the latter the better choice at this point.

# Sensus Configuration
In addition to the parameters defined for [[Remote Data Stores|Remote Data Store]], the Azure data store defines the following parameters:

* `URL`:  The URL for the Azure mobile web service.
* `Key`:  The key (password) for the mobile service.