# Downloading Data from Amazon S3
First, install the [AWS Command Line Interface](http://aws.amazon.com/cli). Assuming you have created and populated an S3 bucket named `sensus` and perhaps a folder named `alpha`, you can download all of your Sensus data with the following command:

    aws s3 cp --recursive s3://sensus/alpha ./data

This will download all objects under `alpha` into the directory `data`, creating the latter if needed.