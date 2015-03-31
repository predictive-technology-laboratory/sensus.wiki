The Amazon S3 Remote Data Store allows Sensus to upload data from the device to Amazon's Simple Storage Service (S3).

# Prerequisites
You must first configure an Amazon S3 account. The best strategy is to use the Identity and Access Management (IAM) service to establish two users:  an administrator, who has full access to all data; and a participant, who is only permitted to upload data to the S3 account. The participant account will be used by all participants in the Sensus-based collection experiment. Each of these users (administrator and participant) should be IAM accounts, i.e., you should not use your root account for either of these two roles. The security policies for each of these roles are shown below:

* For the administrator (full control):

```json
    {
        "Version": "2012-10-17",
        "Statement":
        [
            {
                "Effect": "Allow",
                "Action": "*",
                "Resource": "*"
            }
        ]
    }
```

* For the participant (upload only):

```json
    {
        "Version": "2012-10-17",
        "Statement":
        [
            {
                "Sid": "PermissionForObjectOperations",
                "Effect": "Allow",
                "Action": [ "s3:PutObject" ],
                "Resource": [ "arn:aws:s3:::<BUCKET>/*" ]
            }
        ]
    }
```

In the above policies, `<BUCKET>` is an arbitrary but unique identifier used by Sensus and the S3 environment to indicate the location of data. Once you have created the two users above and attached to them their respective security policies, create a new S3 bucket named `<BUCKET>`. Also, you must keep note of the Access Key and Secret Key for each of the two users.

# Sensus Configuration
In addition to the parameters defined for [[Remote Data Stores|Remote Data Store]], the Amazon S3 data store defines the following parameters:

* `Bucket`: Bucket into which data should be placed (see `<BUCKET`> above).

* `Folder`: A logical folder within `Bucket` where data should be placed. This can be empty.

* `Access Key`:  The Amazon S3 access key associated with the participant account.

* `Secret Key`:  The Amazon S3 secret key associated with the participant account.

# Downloading Data from Amazon S3
First, install the [AWS Command Line Interface](http://aws.amazon.com/cli). Assuming you have created and populated an S3 bucket named `sensus` and perhaps a folder named `alpha`, you can download all of your Sensus data with the following command (or by running [DownloadFromAmazonS3](https://github.com/MatthewGerber/sensus/blob/master/Scripts/DownloadFromAmazonS3.sh)):

    aws s3 cp --recursive s3://sensus/alpha ./data

This will download all objects under `alpha` into the directory `data`, creating the latter if needed. If you would like all of your data to be concatenated into a single file (e.g., for ingest into [[SensusR]]), use the following command after the one above (or run [ConcatenateFiles]((or by running [DownloadFromAmazonS3](https://github.com/MatthewGerber/sensus/blob/master/Scripts/ConcatenateFiles.sh)):

    find ./data -type f -exec sh -c 'cat {} >> ./all_data; echo >> ./all_data' \;

The above command will consolidate all files under `./data` into the file `./all_data`.

Alternatively, you can use a third-party application like [Bucket Explorer](http://www.bucketexplorer.com) to browse and download data from Amazon S3.