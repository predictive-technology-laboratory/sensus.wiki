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
  * Set up an AWS CloudFront reverse proxy from a domain name that you own to the official AWS S3 endpoint. Use your domain name as the endpoint within the [[AWS S3 remote data store|Amazon Simple Storage Service (S3) Remote Data Store]].
  * Install a new certificate into your CloudFront server using the AWS Certificate Manager.
  * Extract the public encryption key from your CloudFront endpoint using a command such as the following, where `server.com` is the domain name that you own.

    `openssl s_client -connect server.com:443 -servername server.com | openssl x509 -pubkey -noout`

  * Add the extracted public encryption key to your AWS S3 remote data store, turn on SSL certificate pinning, and enter your domain name as the `Service URL` within the AWS S3 remote data store.

# Asymmetric Encryption
Sensus is able to use asymmetric key encryption to secure data before transmission from the device to a remote endpoint (e.g., AWS S3). This provides a layer of security on top of SSL encryption and certificate pinning. For example, even if an attacker is able to intercept and decrypt a service request (e.g., write data) to AWS S3 via a man-in-the-middle attack, the attacker would not be able to decrypt the Sensus data payload, which is encrypted with an additional public/private key pair that you control. This protects against two threats. First, it protects against the case where a man-in-the-middle has gained access to your pinned private encryption key and intercepts data. Second, it protects against unauthorized access to Sensus data payloads after storage within the intended system (e.g., within AWS S3). In the latter case, the data payloads are transferred to the correct server, but they live unencrypted on that system. Asymmetric encryption prevents unauthorized access to the data by ensuring that Sensus data payloads can only be decrypted by those who have the asymmetric private encryption key.

To use asymmetric data encryption within Sensus, you must generate a public/private key pair and enter the public key within the [[Protocol]]. You can generate a public/private key pair in the appropriate format using the following steps (on Mac):

* Generate a 2048-bit `RSA PRIVATE KEY`:  `openssl genrsa -des3 -out private.pem 2048`
* Convert the `RSA PRIVATE KEY` to a `PRIVATE KEY`:  `openssl pkcs8 -topk8 -nocrypt -in private.pem`
* Extract the `PUBLIC KEY` for entering into your Sensus [[Protocol]]:  `openssl rsa -in private.pem -outform PEM -pubout -out public.pem`
* Use the `PUBLIC KEY` (public.pem) within your Sensus [[Protocol]].
* Turn on the `Encrypt` option within your AWS S3 remote data store.

Keep all `PRIVATE KEY` information safe and secure. Do not share it.