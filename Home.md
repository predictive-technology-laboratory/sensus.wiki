![Sensus Banner](https://github.com/predictive-technology-laboratory/sensus/blob/develop/Sensus.Android/Resources/app-store/Sensus-feature-graphic.png)

Sensus is a cross-platform (Android and iOS) system for mobile crowd-sensing. Sensus is implemented as an application that runs in the background on mobile devices. While it is running, Sensus monitors various types of information flowing through the device, interacts with the user to solicit information, and coordinates the collection, anonymization, and storage of this information locally on the device as well as remotely on cloud servers.

# Target Users
Sensus has been designed and implemented by researchers at the University of Virginia [Predictive Technology Laboratory](http://ptl.sys.virginia.edu/ptl), for use in experiments related to public health and safety. However, Sensus is a general-purpose system. Researchers in other fields, industrial companies, and individuals interested in self-monitoring might find it useful. The Sensus system is paired with an analytics library written in R ([[SensusR]]), making data ingest, display, and analysis straightforward.

# Obtaining and Using Sensus
Sensus is available for Android from [the Google Play Store](https://play.google.com/store/apps/details?id=edu.virginia.sie.ptl.sensus) and for iOS from [iTunes](https://itunes.apple.com/us/app/sensus-uva/id1053498740). We have not yet started developing the Windows Phone version of Sensus.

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