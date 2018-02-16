# Privacy Policy
View the Sensus privacy policy [[here|Privacy Policy]].
 
# Anonymization
Once Sensus is configured with a [[Protocol]], it will be able to collect, save, and possibly upload information from the device on which it is running. Sensus provides anonymization controls on a per-probe basis. For example, the [[Location Probe]] emits latitude-longitude coordinates. Each of these values can be anonymized by rounding off decimal places, thereby reducing the precision of the coordinates. For example, 73.438373758 degrees west longitude might become 73.43 degrees west longitude, resulting in a precision reduction of approximately 0.72 kilometers. See the individual [[Probe]] pages for more information about anonymization controls that are specific to each Probe. In general the following anonymization methods are available:

* `Anonymous Timeline`:  This anonymizer places timestamps on a timeline that is arbitrarily anchored at some starting time. Timestamps thus anonymized do not have any absolute meaning. They are only meaningful relative to each other.
* `Round to Thousandths/Hundredths/Tenths/Ones/Tens/Hundreds`:  Rounds numbers to the associated place.
* `Hash`:  Computes a cryptographic, one-way hash of text.
* `Omit`:  Omits data value entirely.

# SSL Certificate Pinning
Sensus is able to transmit data from the device to remote servers (e.g., AWS S3). Sensus implements SSL certificate pinning to prevent man-in-the-middle attacks in which a third party poses as the remote server to intercept data. Certificate pinning is achieved by embedding the expected SSL public encryption key within the Sensus [[Protocol]]. Upon connecting to the AWS S3 server, Sensus receives the SSL public encryption key that the server wishes to use to secure the connection. If the server provides the expected public key (i.e., the one embedded within the [[Protocol]], then we can be more confident that either (1) the server is actually our AWS S3 server, or (2) the server is a man-in-the-middle that is trying to use our public encryption key. In the latter case, as long as we have maintained control of the private key, the man-in-the-middle will not be able to decrypt data encrypted with the public encryption key. If the server does not provide the expected public key, Sensus will refuse to transmit data over the connection because it could potentially be decrypted by a man-in-the-middle server that holds the associated private encryption key.

Do the following to implement SSL certificate pinning within Sensus for the AWS S3 remote data store:
  * Set up an AWS CloudFront reverse proxy from a domain name that you own to the official AWS S3 endpoint (s3.amazonaws.com).
  * Install a new certificate into your CloudFront server using the AWS Certificate Manager.
  * Extract the public encryption key from your CloudFront endpoint (e.g., using the developer tools in Chrome on Windows).
  * Use your domain name as the `Pinned Service URL` within the [[AWS S3 remote data store|Amazon Simple Storage Service (S3) Remote Data Store]].
  * Use the extracted public key as the `Pinned Public Key` within the [[AWS S3 remote data store|Amazon Simple Storage Service (S3) Remote Data Store]].
