**Current release version:**  0.7.0-prerelease

**Current minimum Android API level:**  16 (Android Framework 4.1)

The process for publishing a release to GitHub and the app stores is described below. In cases where the steps differ between Visual Studio and Xamarin Studio, the latter is described in parentheses.

* Determine the new Sensus release version based on the version at the top of this file and the [Semantic Versioning Guidelines](http://semver.org). Below, we'll refer to this new version as [RELVERSION].
* Update the release version at the top of this file to be [RELVERSION].
* Check out the most recent version of `develop`.
* Open the Sensus solution.

# Android
* Ensure that Sensus can be built at the current minimum Android API level. If it cannot be built, add backwards-compatible code to get it to build. See [[Backwards Compatibility]] for details on our approach.
* Switch the target framework back to the latest Android version, and ensure that the minimum required API level is set as indicated at the top of this document.
* Switch the Solution Configuration to Release (Project -> Active Configuration -> Release).
* Build the Android.Sensus project, run tests, resolve any errors, and test Sensus by deploying to a physical device (not an emulator).
* Run the release script from the Sensus.Android directory:

    cd Sensus.Android
    ./Release.sh [RELVERSION] /path/to/sensus.keystore [keystore password] [prerelease]

* Publish the signed APK (in `bin/Release`) to Google Play.

# iOS
* Under construction...

# Windows Phone
* Under construction... 