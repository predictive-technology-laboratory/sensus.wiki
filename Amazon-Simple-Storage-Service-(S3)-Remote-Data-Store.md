The Amazon S3 Remote Data Store allows Sensus to upload data from the device to [Amazon's Simple Storage Service (S3)](https://aws.amazon.com/s3). The S3 service is a simple, non-relational storage system that is relatively cheap and easy to use.

# Prerequisites
1. Install the [AWS Command Line Interface (CLI)](https://aws.amazon.com/cli).

1. Install [`jq`](https://stedolan.github.io/jq/download).

1. Sign up for an account with Amazon Web Services, if you don't have one already. The [Free Tier](https://aws.amazon.com/free) is sufficient.

1. Open the [AWS S3 Management Console](https://console.aws.amazon.com/s3) and create a new bucket named anything you wish. The bucket must be unique among all buckets in S3. We'll call this `BUCKET` in the following steps.

1. Download and unzip our [AWS configuration scripts](https://github.com/predictive-technology-laboratory/sensus/blob/develop/Scripts/ConfigureAWS.zip).

1. The Amazon S3 Remote Data Store uses a number of AWS services (Cognito, IAM, and S3) to transfer data from participant devices to S3. Specifically, Sensus connects to a Cognito identity pool, which then assumes an Amazon IAM role with permission to put objects into `BUCKET`. We provide a shell script (unzipped in the previous step) to get all of this up and running quickly. Assuming you have successfully downloaded/installed all of the above prerequisites you should be able to open a terminal, navigate to the ConfigureAWS step unzip in the previous step, and execute the configuration script as follows:

    ./ConfigureAwsForExperiment.sh BUCKET EXPERIMENT

where `BUCKET` is the S3 bucket you created above and `EXPERIMENT` is an arbitrary identifier for the experiment you are designing (letters and spaces only). The script will run all necessary AWS operations and, if successful, output something like the following:

    All done:
	Cognito identity pool ID:  us-east-1:b75b2775-215c-428c-bfbe-4ce5a8278627
	S3 path:  arn:aws:s3:::BUCKET/EXPERIMENT/*

The Cognito identity pool ID should be kept confidential. The S3 path indicates where participants in `EXPERIMENT` will upload data. Use these two values to configure the Remote Data Store, as described below.

# Configuration
In addition to the parameters defined for [[Remote Data Stores|Remote Data Store]], the Amazon S3 data store defines the following parameters:

* `Bucket`: Bucket into which data should be placed (output by the setup script above). Should start with the bucket name (everything after the final colon).
* `Folder`: A logical folder within `Bucket` where data should be placed. This can be empty.
* `Cognito Pool Id`:  The Amazon Cognito identity pool identifier to use for access to S3 (output by the setup script above). Note that Amazon Cognito is not available for all regions. The default region associated with the account, therefore, must be changed to one of the [supported regions](http://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/). This can be done easily by running the aws configure command.

# Downloading Data from Amazon S3
Install the [AWS Command Line Interface](http://aws.amazon.com/cli). Assuming you have created and populated an S3 bucket named `data` and perhaps a folder named `experiment`, you can download all of your Sensus data with the following command (or by running [DownloadFromAmazonS3](https://github.com/MatthewGerber/sensus/blob/master/Scripts/DownloadFromAmazonS3.sh)):

    aws s3 cp --recursive s3://data/experiment ./data

This will download all objects under `experiment` into the directory `data`, creating the latter if needed. Alternatively, you can use a third-party application like [Bucket Explorer](http://www.bucketexplorer.com) to browse and download data from Amazon S3.