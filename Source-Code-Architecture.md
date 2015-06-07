The conceptual organization of Sensus is shown below:

![sensus architecture](https://github.com/MatthewGerber/sensus/blob/master/Architecture/Conceptual.png)

The highest-level object in the Sensus system is the [[Protocol]], which is a container for [[Probes|Probe]] and [[Data Stores|Data Store]]. These objects interact as shown above, gathering, storing, and exchanging information as instructed by the Protocol. Sensus can run multiple Protocols concurrently, each with its own configuration. On top of all of this, Sensus is designed to run on Android, iOS, and Windows Phone, three very different mobile operating systems with drastically different architectures, programming languages, security paradigms, data models, and user interface specifications. The ease with which we have been able to accomplish all of this is a testament to the power of the Xamarin framework. Xamarin enables us to implement a very large, shared foundation for the Sensus system. This shared foundation includes the most complex and development-intensive elements:  everything from the scheduling of Probes and Data Stores to the entire user interface (UI) is implemented in a single set of cross-platform source code files. Our platform-specific implementations (e.g., for Android- or iOS-specific hardware sensor APIs) are often 10-20 lines long. To the user, it appears that we have implemented Sensus with native languages and UI toolkits, once for Android, once for iOS, and once for Windows Phone. In fact, we have implemented nearly everything just one time, including the UI, using 100% C# within a single development environment.

The following sections and pages introduce the architecture of Sensus from a source-code perspective. The target reader is someone who wants to develop Sensus and is already familiar with mobile app development.

# Model-View Separation

# Code Sharing