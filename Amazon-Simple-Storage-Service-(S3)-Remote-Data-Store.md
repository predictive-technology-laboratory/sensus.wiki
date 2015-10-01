The Amazon S3 Remote Data Store allows Sensus to upload data from the device to Amazon's Simple Storage Service (S3).

# Prerequisites
The Amazon S3 Remote Data Store uses Amazon Cognito to connect to the S3 service. Specifically, Sensus connects to a Cognito identity pool, which then assumes an Amazon IAM role with permission to put objects into an S3 bucket. We provide [a shell script](https://github.com/predictive-technology-laboratory/sensus/blob/master/Scripts/ConfigureAwsForExperiment.sh) to get all of this up and running quickly. Run this script as follows:

    ./ConfigureAwsForExperiment.sh E1

where `E1` is an identifier for the experiment you are designing (alphanumeric characters only). This script requires the [AWS Command Line Interface](http://aws.amazon.com/cli) as well as the [jq](http://stedolan.github.io/jq) parser for JSON. As long as the AWS account that runs the script has the proper administrative privileges, the script will run all necessary operations and output the Cognito identity pool identifier as well as the S3 bucket identifier. Use these two identifiers to configure the Remote Data Store, as described below.

# Sensus Configuration
In addition to the parameters defined for [[Remote Data Stores|Remote Data Store]], the Amazon S3 data store defines the following parameters:

* `Bucket`: Bucket into which data should be placed (output by the setup script above). Should start with the bucket name (everything after the final colon).

* `Folder`: A logical folder within `Bucket` where data should be placed. This can be empty.

* `Cognito Pool Id`:  The Amazon Cognito identity pool identifier to use for access to S3 (output by the setup script above). Note that Amazon Cognito is not available for all regions. The default region associated with the account, therefore, must be changed to one of the [supported regions](http://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/). This can be done easily by running the aws configure command.

# Downloading Data from Amazon S3
First, install the [AWS Command Line Interface](http://aws.amazon.com/cli). Assuming you have created and populated an S3 bucket named `sensus` and perhaps a folder named `experiment`, you can download all of your Sensus data with the following command (or by running [DownloadFromAmazonS3](https://github.com/MatthewGerber/sensus/blob/master/Scripts/DownloadFromAmazonS3.sh)):

    aws s3 cp --recursive s3://sensus/experiment ./data

This will download all objects under `experiment` into the directory `data`, creating the latter if needed. If you would like all of your data to be concatenated into a single file (e.g., for ingest into [[SensusR]]), use the following command after the one above (or run [ConcatenateFiles](https://github.com/MatthewGerber/sensus/blob/master/Scripts/ConcatenateFiles.sh)):

    find ./data -type f -exec sh -c 'cat {} >> ./all_data; echo >> ./all_data' \;

The above command will consolidate all files under `./data` into the file `./all_data`.

Alternatively, you can use a third-party application like [Bucket Explorer](http://www.bucketexplorer.com) to browse and download data from Amazon S3.