# [Sensus](http://en.wiktionary.org/wiki/sensus) (Latin / noun)
* perception, capability of feeling, ability to perceive
* a feeling, sentiment
* (poetic) understanding, reason

Sensus is a cross-platform (Android, iOS, and Windows Phone) system for mobile crowd-sensing. Sensus is implemented as an application that runs in the background on mobile devices. While it is running, Sensus monitors various types of information flowing through the device, interacts with the user to solicit information, and coordinates the collection, anonymization, and storage of this information locally as well as remotely.

# Target Users
Sensus has been designed and implemented by researchers at the University of Virginia [Predictive Technology Laboratory](http://ptl.sys.virginia.edu/ptl); however, Sensus is a general-purpose system. Researchers in other fields, industrial companies, and individuals interested in self-monitoring might find it useful. The Sensus system is paired with an analytics library written in R ([[SensusR]]), making data ingest, display, and analysis straightforward.

# Obtaining and Using Sensus
Sensus is currently under development, but an early release is available for testing from the Google Play Store (Android only). To become a tester, please visit our [Google Group](https://groups.google.com/forum/#!forum/sensus-mobile-sensing). The iOS version of Sensus can be compiled from the source code in this repository. The iOS version is not yet available in the iOS App Store. We have not yet started the Windows Phone version.

We are developing an end-user [[manual|Sensus Manual]].

# Data Collection
The list of data types collected varies across platforms and devices. The current list can be found [here](https://github.com/MatthewGerber/sensus/wiki/Probe#sensus-probes). Availability of these data types will depend on the device being used.

# Analytics
The Sensus system is paired with an analytics library written in R ([[SensusR]]), making data ingest, display, and analysis straightforward. Our goal is to provide end-to-end functionality for data acquisition through analysis and visualization.

# Development
Sensus has been developed under the Apache 2.0 license, and you are welcome to contribute to its development. Below, you will find some useful information:
* [[Configuring a Development System]]
* [[Source Code Architecture]]
* [[Development Guidelines]]
* [Issues](https://github.com/MatthewGerber/sensus/issues)
* [[Releasing Sensus]]

# Support
Have questions or suggestions? Please send them to uva.ptl@gmail.com.