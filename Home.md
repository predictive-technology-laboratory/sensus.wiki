# Overview
Sensus is a cross-platform (Android, iOS, and Windows Phone) system for mobile crowd-sensing. Sensus is implemented as an application that runs in the background on mobile devices. While it is running, Sensus monitors various types of data flowing through the device and coordinates the storage of these data locally as well as remotely. Sensus is currently under development, with an early release being available for Android (see below). Other platforms (iOS and Windows Phone) should be coming along soon(ish).

# Who might want to use Sensus?
Sensus has been designed and implemented by researchers at the University of Virginia [Predictive Technology Laboratory](http://ptl.sys.virginia.edu/ptl); however, Sensus is a general-purpose system. Researchers in other fields, industrial companies, and individuals interested in self-monitoring might find it useful. The Sensus system is paired with an analytics library written in R ([[SensusR]]), making data ingest, display, and analysis straightforward.

# What is Sensus capable of collecting?
The list of data types collected varies across platforms and devices. The current list is shown below, with platform availability indicated in parentheses -- (A)ndroid, (i)OS, and (W)indows Phone:
* Running applications (A)
* Text messages (A)
* Phone calls (A)
* Bluetooth proximity (A)
* Light level (A)
* Sound level (A)
* Battery level (A)
* Screen on/off (A)
* Altitude (A)
* Compass heading (A)
* Location (A)
* Acceleration (A)
* Speed (A)
* Cell tower (A)
* WLAN access point (A)
* Interactive scripts (A)

Again, actual availability and reliability of these data types will depend on the actual device being used.

# Using Sensus
Sensus is currently under development, but an alpha (very early) release is available from the Google Play Store (Android only). To become an alpha tester, please visit our [Google Group](https://groups.google.com/forum/#!forum/sensus-mobile-sensing). We are currently working on an end-user [[manual|Sensus Manual]].

# The SensusR Package
The Sensus system is paired with an analytics library written in R ([[SensusR]]), making data ingest, display, and analysis straightforward. Our goal is to provide end-to-end functionality for data acquisition through analysis and visualization.

# Developing Sensus
Sensus has been developed under the Apache 2.0 license, and you are welcome to contribute to its development. Below, you will find some useful information:
* [[Configuring a Development System]]
* [Issues](https://github.com/MatthewGerber/sensus/issues)
* [[Releasing Sensus]]