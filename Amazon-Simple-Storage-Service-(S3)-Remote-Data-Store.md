The Amazon S3 Remote Data Store allows Sensus to upload data from the device to [Amazon's Simple Storage Service (S3)](https://aws.amazon.com/s3). The S3 service is a simple, non-relational storage system that is relatively cheap and easy to use.

# Prerequisites
* Sign up for an account with Amazon Web Services, if you don't have one already. The [Free Tier](https://aws.amazon.com/free) is sufficient.

* Install the [AWS Command Line Interface (CLI)](https://aws.amazon.com/cli).

* Install the [`jq`](https://stedolan.github.io/jq) command-line program.

* Download and unzip our [AWS configuration scripts](https://github.com/predictive-technology-laboratory/sensus/raw/develop/Scripts/ConfigureAWS.zip).

* Run the following command to configure an S3 bucket for use within a Sensus Amazon S3 Remote Data Store, where `REGION` is the region in which your bucket will reside (e.g., `us-east-1`), and ROOT_ID is the 12-digit (no dashes) AWS account identifier that will own your data:

    ```
    ./ConfigureAwsForExperiment.sh REGION ROOT_ID
    ```

* The previous command will create a bucket and an IAM user with read-only access to the data. If successful, the command will output something like the following:

    ```
    All done. Bucket:  21bfc3a9-a24f-4746-b9fb-58dc4669dd01
    ```

* The bucket ID should be kept confidential. Use this value to configure the Amazon S3 Remote Data Store as described below.

# Configuration
In addition to the parameters defined for [[Remote Data Stores|Remote Data Store]], the Amazon S3 Remote Data Store defines the following parameters:

* `Region`: The AWS region in which `Bucket` resides.
* `Bucket`: The AWS S3 bucket into which data should be placed (this is the bucket identifier in the prerequisite steps above).
* `Folder`: A folder within `Bucket` where data should be placed.
* `Compress`:  Whether or not to compress the files submitted to S3 via gzip.
* `Encrypt`:  Whether or not to apply asymmetric key encryption to S3 data payloads. If this is enabled, then you must provide a public encryption key to the [[Protocol]]. You can generate a public encryption key following [[these instructions|Privacy and Anonymization#asymmetric-encryption]].
* `Pinned Service URL`:  Alternative URL to use for S3, instead of the default. Used to set up SSL certificate pinning.
* `Pinned Public Key`:  Pinned SSL public encryption key associated with `Pinned Service URL`.

# Downloading Data from Amazon S3
Install the [AWS Command Line Interface](http://aws.amazon.com/cli). Assuming you have created and populated an S3 bucket named `BUCKET` and a folder named `FOLDER`, you can download all of your Sensus data in a few different ways:

1. You can use the functions (e.g., `sensus.sync.from.aws.s3`) in the [SensusR](https://cran.r-project.org/web/packages/SensusR/index.html) package.

1. You can execute the following command to download everything to a directory named `data` on your desktop:

    ```
    aws s3 cp --recursive s3://BUCKET/FOLDER ~/data
    ```

1. You can run [DownloadFromAmazonS3](https://raw.githubusercontent.com/predictive-technology-laboratory/sensus/master/Scripts/ConfigureAWS/DownloadFromAmazonS3.sh).

1. You can use a third-party application like [Bucket Explorer](http://www.bucketexplorer.com) to browse and download data from Amazon S3.