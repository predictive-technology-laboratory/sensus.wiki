**Current release version:**  2.0.1

The process for publishing a release to GitHub and the app stores is described below. In cases where the steps differ between Visual Studio and Xamarin Studio, the latter is described in parentheses.

* Determine the new Sensus release version based on the version at the top of this file and the [Semantic Versioning Guidelines](http://semver.org). Below, we'll refer to this new version as [RELVERSION].
* Update the release version at the top of this file to be [RELVERSION].
* Check out the most recent version of `develop`.
* Open the Sensus solution.

# Android
**Current minimum Android API level:**  16 (Android Framework 4.1)
* Ensure that Sensus can be built at the current minimum Android API level. If it cannot be built, add backwards-compatible code to get it to build. See [[Backwards Compatibility]] for the recommended approach.
* Switch the target framework back to the latest Android version, and ensure that the minimum required API level is set as indicated above.
* Switch the Solution Configuration to Release (Project -> Active Configuration -> Release).
* Build the Android.Sensus project, resolve any errors, and test Sensus by deploying to a physical device (not an emulator).
* Regenerate AndroidClassDiagram.png (requires Visual Studio).
* Close Visual (Xamarin) Studio.
* Run `ReleaseAndroidSensus.sh` from within the Sensus.Android directory.
* Publish the signed APK (in `bin/Release`) to Google Play.

# iOS 
* Check out the release tag created for the Android version of Sensus (see above for steps).
* Set the Version to [RELVERSION] under Build -> iOS Application.
* Set the encryption key.
* Set the build configuration to Release | iPhone.
* From the Build menu, select Archive for Publishing.
* Select the new archive and then select Sign and Distribute, and save to disk.
* Reset the encryption key.
* Commit all changes to master and develop branches:  `git stash && git checkout master && git stash pop && git commit -a -m "Created iOS v[RELVERSION]" && git checkout develop && git merge master && git push`
* Publish IPA file for ad-hoc distribution.

# Windows Phone
* Under construction... 