**Current release version:**  0.5.0-prerelease

**Current minimum Android API level:**  16 (Android Framework 4.1)

The process for publishing a release to GitHub and the app stores is described below. In cases where the steps differ between Visual Studio and Xamarin Studio, the latter is described in parentheses.

* Check out the most recent version of `develop`.
* Open the Sensus solution.
* Determine the new Sensus release version based on the version at the top of this file and the [Semantic Versioning Guidelines](http://semver.org). Below, we'll refer to this new version as [RELVERSION].
* Update the release version at the top of this file to be [RELVERSION].

# Platform-Specific Steps

## Android
* Ensure that Sensus can be built at the current minimum Android API level. If it cannot be built, add backwards-compatible code to get it to build. See [[Backwards Compatibility]] for details on our approach.
* Switch the target framework back to the latest Android version, and ensure that the minimum required API level is set as indicated at the top of this document.
* Right-click on the Sensus.Android project, select Properties (Options), go to Android Manifest (Android Application), and increment "Version number" by 1.
* Also under Android Manifest (Android Application), set "Version name" to [RELVERSION].
* In Sensus.Android, Properties, AssemblyInfo.cs, update the "Assembly Version" and "Assembly File Version" to be [RELVERSION]. Note that .NET requires version identifiers in a.b.c.d format, but [RELVERSION] follows Semantic Versioning guidelines (a.b.c-xxxx). To get around this, use a.b.c.0 in AssemblyInfo.cs.
* Build the Android.Sensus project, run tests, resolve any errors, and test Sensus by deploying to a physical device (not an emulator).

## iOS
* Under construction...

## Windows Phone
* Under construction... 

# Platform-Neutral Steps
* Close Visual Studio (Xamarin Studio).
* Commit all changes to `develop` with message "Preparing for [RELVERSION] release." and push `develop` to GitHub.
* Check out `master`.
* Merge `develop` into `master`.
* Push `master` to GitHub.
* On GitHub, draft a new release based on the commit you just made to `master`, with release tag "[platform]-v[RELVERSION]" and release title "[platform] Sensus release v[RELVERSION]", where [platform] is "Android", "iOS", or "WinPhone".
* Pull down the new release tag (e.g., `git pull`).
* Check out the new release tag (e.g., `git checkout Android-v0.1.0-prerelease`). Don't worry about running in "detached head" state, but NOTE:  You cannot make any changes at this point. If you find something that needs to be changed, you must delete the release/tag you just created, go back to `develop`, and start the release process over.
* Open the Sensus solution in Visual Studio (Xamarin Studio).

# Platform-Specific Steps

## Android
* Switch the Solution Configuration to AppStore (Project -> Active Configuration -> AppStore).
* Right-click on the Sensus.Android project, select Properties, go to Android Options, and disable "developer instrumentation" (change Configuration to Release under Android project Options -> Android Build).
* Rebuild the Sensus.Android project.
* Select Tools -> Android -> Publish Android App... (Project -> Publish Android Application...)
* Sign the APK with the Sensus keystore and save it locally.
* Publish APK to Google Play.

## iOS
* Under construction...

## Windows Phone
* Under construction... 

# Platform-Neutral Steps
* You can now delete the release tag from your local repository if you wish (e.g., `git tag -d Android-v0.1.0-prerelease`).