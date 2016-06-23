![Sensus Banner](https://github.com/predictive-technology-laboratory/sensus/blob/develop/Sensus.Android/Resources/app-store/Sensus-feature-graphic.png)

Sensus is a system for crowd-sensing, a task that is closely related to [experience sampling](https://en.wikipedia.org/wiki/Experience_sampling_method) and ecological momentary assessment. Sensus is implemented as an application that runs on Android and iOS mobile devices. While it is running, Sensus monitors various types of information flowing through the device, interacts with the user to solicit information, and coordinates the collection, anonymization, and storage of this information locally on the device as well as remotely on cloud servers. Key features include the following:

* **In-app configuration of sensing plans** There is only one app to install. You use the app to design a sensing plan, which can be immediately distributed to participants who execute the plan within the app on their devices.
* **Randomized controlled trials** Multiple sensing plans can be delivered to participants in bundles that support double-blind assignment of participants to plan variations. This supports randomized controlled trials of plan parameters.
* **Minimal infrastructure requirements** The app is entirely self-contained. No external servers are required unless you would like to push data to the cloud (e.g., Amazon) for centralized storage, which is supported with minimal effort.
* **Gathering of information from a wide range of hardware and software sensors** A complete list can be found [here](https://github.com/predictive-technology-laboratory/sensus/wiki/Probe#current-sensus-probes).
* **Fine-grained anonymization controls** You decide which aspects of the data are anonymized and how the anonymization is done.
* **Device-initiated custom surveys** Prompt participants to complete custom surveys that are triggered by sensed data. For example, surveys can be triggered on the basis GPS location or proximity to points of interest; speed, acceleration, light and sound levels; after phone calls or text messages; and so on. Virtually any [probed data](https://github.com/predictive-technology-laboratory/sensus/wiki/Probe#current-sensus-probes) can be used to trigger a custom survey.
* **Cross-platform compatibility with native performance and UI** Our software architecture allows 80% of Sensus code to be shared between Android and iOS, including the entire UI. All code and UI elements execute natively for performance and user experience.

# Target Users
Sensus has been designed and implemented by researchers at the University of Virginia [Predictive Technology Laboratory](http://ptl.sys.virginia.edu/ptl), for use in experiments related to public health and safety. However, Sensus is a general-purpose system. Researchers in other fields, industrial companies, and individuals interested in self-monitoring might find it useful. The Sensus system is paired with an analytics library written in R ([[SensusR]]), making data ingest, display, and analysis straightforward.

# Obtaining and Using Sensus
Sensus is available for Android from [the Google Play Store](https://play.google.com/store/apps/details?id=edu.virginia.sie.ptl.sensus) and for iOS from [iTunes](https://itunes.apple.com/us/app/sensus-uva/id1053498740). We are developing an end-user [[Manual|Sensus Manual]]. Take a look at our [[Common Problems]] page for tips on using Sensus. You can also take a look at the [[Contributed Resources]] from others who have used Sensus.

# Data Collection
The list of data types collected varies across platforms and devices. The current list can be found [here](https://github.com/MatthewGerber/sensus/wiki/Probe#sensus-probes). Availability of these data types will depend on the device being used.

# Analytics
The Sensus system is paired with an analytics library written in R ([[SensusR]]), making data ingest, display, and analysis straightforward. Our goal is to provide end-to-end functionality for data acquisition through analysis and visualization.

# Development
Sensus has been developed under the Apache 2.0 license, and you are welcome to contribute to its development. Below, you will find some useful information:
* [[Configuring a Development System]]
* [[Source Code Architecture]]
* [[Developing Sensus]]
* [Issues](https://github.com/MatthewGerber/sensus/issues)
* [[Releasing Sensus]]

# Support
Have questions or suggestions? Interested in using Sensus in one of your studies? Please contact uva.ptl@gmail.com. Also, take a look at our [[Common Problems]] page.