# Privacy Policy
View the Sensus privacy policy [[here|Privacy Policy]].
 
# Anonymization
Once Sensus is configured with a [[Protocol]], it will be able to collect, save, and possibly upload information from the device on which it is running. Sensus provides anonymization controls on a per-probe basis. For example, the [[Location Probe]] emits latitude-longitude coordinates. Each of these values can be anonymized by rounding off decimal places, thereby reducing the precision of the coordinates. For example, 73.438373758 degrees west longitude might become 73.43 degrees west longitude, resulting in a precision reduction of approximately 0.72 kilometers. See the individual [[Probe]] pages for more information about anonymization controls that are specific to each Probe. In general the following anonymization methods are available:

* `Anonymous Timeline`:  This anonymizer places timestamps on a timeline that is arbitrarily anchored at some starting time. Timestamps thus anonymized do not have any absolute meaning. They are only meaningful relative to each other.
* `Round to Thousandths/Hundredths/Tenths/Ones/Tens/Hundreds`:  Rounds numbers to the associated place.
* `Hash`:  Computes a cryptographic, one-way hash of text.
* `Omit`:  Omits data value entirely.

# Asymmetric Encryption
Sensus is able to use asymmetric key encryption to secure data before transmission from the device to a remote endpoint (e.g., AWS S3). This provides a layer of security on top of SSL encryption that is used to secure the connection between Sensus and the remote endpoint. For example, even if an attacker is able to intercept and decrypt a service request (e.g., write data) to AWS S3 via a man-in-the-middle attack, the attacker would not be able to decrypt Sensus data, which are encrypted with an additional public/private key pair that you control. In order to do this, you must generate your public/private key pair and enter the public key within the [[Protocol]]. You can generate a public/private key pair in the appropriate format using the following steps (on Mac):

* Generate a 2048-bit `RSA PRIVATE KEY`:  `openssl genrsa -des3 -out private.pem 2048`
* Convert the `RSA PRIVATE KEY` to a `PRIVATE KEY`:  `openssl pkcs8 -topk8 -nocrypt -in private.pem`
* Extract the `PUBLIC KEY` for entering into your Sensus [[Protocol]]:  `openssl rsa -in private.pem -outform PEM -pubout -out public.pem`

Keep all `PRIVATE KEY` information safe and secure. Do not share it. Use the `PUBLIC KEY` (public.pem) within your Sensus [[Protocol]] to encrypt data.