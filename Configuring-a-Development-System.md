Sensus is built on top of the [Xamarin](http://www.xamarin.com) framework. The reason for this is two-fold:  first, we aim for a crowd-sensing system that runs on all devices, be they Android, iOS, or Windows Phone; second, we do not have a large software development team to reimplement Sensus from scratch on each mobile OS. Xamarin allows us to write the vast majority of our code one time and run it natively on each mobile OS. This includes the user interface. A small amount of functionality must be reimplemented for each OS (e.g., interacting with the hardware sensors), but the overall economy of our approach is substantial. The tradeoff is cost:  Xamarin is not free, and C# (Xamarin's high-level language) is not as popular as Java (for Android) or Objective-C/Swift (for iOS). However, the tradeoff makes sense for our purposes as a research laboratory with minimal development staff.

# Requirements
Developing Sensus requires the following:

* Sensus for Android:  Mac or Windows 7 OS with Xamarin Business
* Sensus for iOS:  Mac (with optional Windows 7) OS with Xamarin Business
* Sensus for Windows:  Windows 8 OS with Xamarin Business

See the Xamarin documentation for additional information on these requirements.

# Setup
After installing Xamarin (targeting Xamarin Studio or Visual Studio), you should open Xamarin/Visual Studio and grab any remaining updates for the environment. Next, fork the official Sensus repository to your personal GitHub account and then clone the Sensus repository from your personal GitHub account to your local machine. Next, open the Sensus solution within Xamarin/Visual Studio. The IDE should automatically restore the packages and components required for the solution, and you should be able to build the solution. Sometimes, Xamarin Studio will have trouble restoring the Xamarin Components used by Sensus. If it looks like the components are stuck at "Resolving Component...", try restarting Xamarin Studio, perhaps multiple times.

After things are compiling properly, close Xamarin/Visual Studio and check that no modifications have been made to your local repository. If any changes have been made, they are probably due to reordering of certain files (e.g., project references within the .csproj files). Since the order of these files does not matter, you can safely `git checkout .` from the root of your Sensus repository to undo these changes.

Lastly, create a symbolic link from `Scripts/git-pre-commit.sh` to `.git/hooks/pre-commit` in your local Sensus repository and make the script executable. For example:

    ln -s [FULL PATH TO SENSUS REPO]/Scripts/git-pre-commit.sh [FULL PATH TO SENSUS REPO]/.git/hooks/pre-commit
    chmod +x [FULL PATH TO SENSUS REPO]/.git/hooks/pre-commit

You now have a clean, compiling version of Sensus. Head on over to [[Source Code Architecture]] to learn more.

# Contributing Source Code
If you would like to contribute source code to the Sensus project, please follow the steps below:
  1. Fork the Sensus repository on GitHub to your personal GitHub account.
  1. Clone your GitHub Sensus repository to your local machine and follow the above setup instructions to compile the source code.
  1. [Create an issue](https://github.com/predictive-technology-laboratory/sensus/issues/new) describing the feature or bug fix. Mention @predictive-technology-laboratory/owners in the description to let us know about the issue, and we will create a new branch within the Sensus repository for your work.
  1. Fetch the new branch into your local repository, make your changes within this branch, and push the branch back up to GitHub.
  1. Create a pull request from your GitHub Sensus repository into our GitHub Sensus repository. We will review the pull request, suggest changes, and eventually merge the changes into develop.

# Common Problems

## Android

### INSTALL_FAILED_UPDATE_INCOMPATIBLE
If you develop on multiple machines (e.g., laptop, desktop, etc.) or if you switch from a source code build/deploy to the Google Play Store app (or vice versa), you may run into the following deployment error:

    Deployment failed because of an internal error: Failure [INSTALL_FAILED_UPDATE_INCOMPATIBLE]

This means that the currently installed Sensus is not signed by the same authority as the version you are trying to deploy. The solution is simple:

    adb uninstall edu.virginia.sie.ptl.sensus

This will uninstall the Sensus app from your device, deleting all data associated with the application. After uninstalling, you should be able to deploy your app to your device.
