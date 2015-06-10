The conceptual organization of Sensus is shown below:

![sensus architecture](https://github.com/predictive-technology-laboratory/sensus/blob/master/Architecture/Conceptual.png)

From the user's perspective, the highest-level object in the Sensus system is the [[Protocol]], which is a container for [[Probes|Probe]] and [[Data Stores|Data Store]]. These objects interact as shown above, gathering, storing, and exchanging information as instructed by the Protocol. Sensus can run multiple Protocols concurrently, each with its own configuration. On top of all of this, Sensus is designed to run on Android, iOS, and Windows Phone, three very different mobile operating systems with drastically different architectures, programming languages, security paradigms, data models, and user interface specifications. The ease with which we have been able to accomplish all of this is a testament to the power of the Xamarin framework. Xamarin enables us to implement a very large, shared foundation for the Sensus system. This shared foundation includes the most complex and development-intensive elements:  everything from the scheduling of Probes and Data Stores to the entire user interface (UI) is implemented in a single set of cross-platform source code files. Our platform-specific implementations (e.g., for Android- or iOS-specific hardware sensor APIs) are often 10-20 lines long. To the user, it appears that we have implemented Sensus with native languages and UI toolkits, once for Android, once for iOS, and once for Windows Phone. In fact, we have implemented nearly everything just one time, including the UI, using 100% C# within a single development environment.

The following sections and pages introduce the architecture of Sensus from a source-code perspective. The target reader is someone who wants to develop Sensus and is already familiar with mobile app development.

# Overall Organization
The overall organization of the Sensus codebase is shown below:

![source architecture](https://github.com/predictive-technology-laboratory/sensus/blob/master/Architecture/Source.png)

At the bottom layer are two projects, `SensusService` and `SensusUI`. If you are familiar with the model-view (MV) and model-view-controller (MVC) paradigms, you can think of `SensusService` as containing model classes and `SensusUI` as containing view classes. All UI implementations should reside in `SensusUI`. Everything else should reside in `SensusService`. These two projects form a shared foundation for all Sensus deployments. They are incorporated into upper layers through the [Shared Project](http://developer.xamarin.com/guides/cross-platform/application_fundamentals/building_cross_platform_applications/sharing_code_options/#Shared_Projects) mechanism. For example, when you compile the `Sensus.Android` project, you automatically pull in the `SensusService` and `SensusUI` projects. The same thing happens when you compile the `Sensus.iOS` and `Sensus.WinPhone` projects. These compilations produce native Android, iOS, and Windows Phone binaries, respectively.

Whenever possible, Sensus functionality is pushed into the `SensusService` and `SensusUI` projects. The reason for this is simple:  Everything in these projects is available, without reimplementation, in each of the Android, iOS, and Windows Phone deployments. For example, consider the [[File Local Data Store]], which takes data readings from [[Probes|Probe]] and puts them into a local file on the device. This class exists within `SensusService`. Thus, it is implemented one time and runs identically---and natively---on each of the three platforms. This overall architecture provides a uniform experience across the platforms and makes debugging and fixing code very efficient.

Of course, we cannot implement everything within the `SensusService` and `SensusUI` projects. This is due to platform-specific APIs for things like hardware sensors (e.g., the accelerometer) and certain UI elements (e.g., dialogs). In these situations, we must implement functionality once for Android, once for iOS, and once for Windows Phone. In our experience, the balance between implementations in the shared layer versus implementations in the platform-specific layer weighs heavily in favor of the shared layer. Read the Xamarin documentation on [Platform Divergence](http://developer.xamarin.com/guides/cross-platform/application_fundamentals/building_cross_platform_applications/part_4_-_platform_divergence_abstraction_divergent_implementation) for more information.

# Class Diagrams
Upon each release of Sensus, we generate a class diagram for each platform:
* [Android](https://raw.githubusercontent.com/predictive-technology-laboratory/sensus/master/Sensus.Android/AndroidClassDiagram.png)
* [iOS](https://raw.githubusercontent.com/predictive-technology-laboratory/sensus/master/Sensus.iOS/iOSClassDiagram.png)

# The Central `SensusService` Object:  `SensusServiceHelper`
The [`SensusServiceHelper`](https://github.com/predictive-technology-laboratory/sensus/blob/master/SensusService/SensusServiceHelper.cs) class is implemented as a singleton, and this singleton object coordinates the execution of Sensus. It keeps track of all Protocols and their associated objects, and it contains a number of abstract properties and method. These abstract members are overridden in platform-specific versions ([`AndroidSensusServiceHelper`](https://github.com/predictive-technology-laboratory/sensus/blob/master/Sensus.Android/AndroidSensusServiceHelper.cs), [`iOSSensusServiceHelper`](https://github.com/predictive-technology-laboratory/sensus/blob/master/Sensus.iOS/iOSSensusServiceHelper.cs), and [`WinPhoneSensusServiceHelper`](https://github.com/predictive-technology-laboratory/sensus/blob/master/Sensus.WinPhone/WinPhoneSensusServiceHelper.cs)) to realize the full Sensus execution flow for the three platforms.

# The Cross-Platform Sensus UI
The [Sensus UI](https://github.com/predictive-technology-laboratory/sensus/tree/master/SensusUI) relies primarily on standard elements:  labels, text boxes, and scrollable lists. Because of this, we are able to use [Xamarin Forms](http://xamarin.com/forms) for all of our UI implementation work. Instead of using Xamarin Forms XAML, we have opted to generate the entire Sensus UI programmatically. For example, consider the following snippet from the [Probe](https://github.com/predictive-technology-laboratory/sensus/blob/master/SensusService/Probes/Probe.cs) class: 

    [OnOffUiProperty("Enabled:", true, 2)]
    public bool Enabled
    {
        ...
    }

By decorating the `Enabled` property with the `OnOffUiProperty`, the UI for all Probes will be programmatically rendered as follows (notice the `Enabled` toggle, which is programmatically rendered from the above attribute):

<img src="https://raw.githubusercontent.com/predictive-technology-laboratory/sensus/master/Sensus.Android/Screenshots/battery_probe.png" width="300" align="middle" vspace="10px">

Many other classes contain similar decorations on their properties, and the associated pages are rendered in a similar fashion. The names on classes within [Sensus UI](https://github.com/predictive-technology-laboratory/sensus/tree/master/SensusUI) should be self-explanatory:  the [`ProbesPage`](https://github.com/predictive-technology-laboratory/sensus/blob/master/SensusUI/ProbesPage.cs) class displays a list of Probes, and the [`ProbePage`](https://github.com/MatthewGerber/sensus/blob/master/SensusUI/ProbePage.cs) displays a single Probe. Similar patterns hold for other pages.
