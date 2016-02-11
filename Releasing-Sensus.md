The process for publishing a release to GitHub and the app stores is described below. In cases where the steps differ between Visual Studio and Xamarin Studio, the latter is described in parentheses.

* For Android...
  * Ensure that Sensus can be built at the current minimum Android API level (16; Android Framework 4.1). If it cannot be built, add backwards-compatible code to get it to build. See [[Backwards Compatibility]] for the recommended approach.
  * Switch the target framework back to the latest Android version, and ensure that the minimum required API level is set as indicated above.
  * Regenerate AndroidClassDiagram.png (requires Visual Studio).
* For iOS...
  * Regenerate iOSClassDiagram.png (requires Visual Studio).
* Close Visual (Xamarin) Studio.
* Run `ReleaseSensus.sh` from within the root Sensus directory on the branch you wish to release from. Determine the new Sensus release version based on the [latest release version](https://github.com/predictive-technology-laboratory/sensus/releases) and [subsequent changes](https://github.com/predictive-technology-laboratory/sensus/compare/master...develop), following [Semantic Versioning Guidelines](http://semver.org).
  * The release script will upload the Android APK to Google Play.
  * The release script will compile the iOS IPA into `Sensus.iOS/bin/iPhone/Release`. This IPA can be released [ad-hoc](https://developer.xamarin.com/guides/ios/deployment,_testing,_and_metrics/app_distribution/ad-hoc-distribution).
  * If you wish to release via iTunes Connect, reopen Xamarin Studio, enter any required keys, select a build configuration suitable for the app store, and select Build -> Archive for Publishing.

# Releasing During An Experiment
While an experiment is running, the only releases allowed are those involving backward-compatible enhancements and backward-compatible bug fixes, where backward-compatible means that the current experimental Protocol can be run on the newly released version without modification. If the `develop` branch has not accumulated any backward-incompatible commits since the experiment was started:

1. Commit changes to the `develop` branch.
1. Run `ReleaseSensus.sh` from the `develop` branch.

If the `develop` branch has accumulated backward-incompatible commits since the experiment was started:

1. If this is the first such release, create a new branch based on the commit used to start the current experiment. Call this `experiment-branch`.
1. Commit changes to the `develop` branch.
1. `git cherry-pick` the backward-compatible commit(s) from `develop` into `experiment-branch`.
1. Run `ReleaseSensus.sh` from `experiment-branch`.