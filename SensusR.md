SensusR is a package written for the [R Statistical Computing Environment](http://www.r-project.org). The purpose of SensusR is to make ingest, analysis, and visualization of Sensus data straightforward.

# Installing SensusR
SensusR is available directly through [CRAN](http://cran.r-project.org/web/packages/SensusR/index.html), but you should probably install it via the usual method (`install.packages` on the command line or through the menu system in RStudio). You can also obtain source packages for SensusR directly from the GitHub [repository](https://github.com/MatthewGerber/sensus/tree/master/SensusR/Releases). If you download the source archive, use the following command to install the package, editing the path appropriately for your machine:

    install.packages("/path/to/source_file.tar.gz", repos = NULL, type = "source")

After installation, call `library(SensusR)` to load the package and see the package help for details on available functions and their use.

# Obtaining Sensus Data
The approach to obtaining your Sensus data will depending on how you have configured your [[Protocol]]. In particular, it will depend on your choice of [[Local Data Store]], [[Remote Data Store]], and configuration of each. Below are some common configurations and approaches for downloading the associated Sensus data.

### File Local Data Store + Amazon S3 Remote Data Store
To obtain data stored in your Amazon S3 bucket, follow the [Amazon S3 instructions](https://github.com/MatthewGerber/sensus/wiki/Amazon-Simple-Storage-Service-(S3)-Remote-Data-Store#downloading-data-from-amazon-s3). This is probably the best approach to remote storage.

### File Local Data Store + Azure Remote Data Store
We have experimented with the use of Microsoft's Azure cloud infrastructure for storage of Sensus data. This is a feasible solution, but we have not yet determined the best way to transfer data from the remote database to local storage (solutions welcome!).

### File Local Data Store Only (No Remote Data Store)
In some situations (e.g., where privacy is a major concern), it might be better to store all Sensus data locally on the participant's device. The tradeoff, of course, is usage of the device's on-board storage, which might be substantial over time. Nonetheless, if remote storage is not possible, then no other alternatives exist. To share the data that have accumulated in the Local Data Store, go [[here|Local Data Store]].

# Using SensusR

# Developing SensusR