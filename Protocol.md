A Protocol is a container for a set of [[Probes|Probe]], a [[Local Data Store]], and a [[Remote Data Store]]. A Protocol essentially defines a plan for collecting, anonymizing, and storing data from a device.

# Walk-Through:  Creating a Protocol
In this walk-through, you will use Sensus to create a new Protocol that collects data from the compass and GPS sensors.

After installation, most of the instructions for creating and running a Protocol are common for Android and iOS users.

Let us start by opening Sensus. The first screen that would appear looks like this:

<p align="center">
<img src="https://github.com/trishalaneeraj/sensus/blob/master/Screenshots_for_Wiki/Home%20Screen.png" width="150" align="center" vspace="10px">
</p>

 
The user interface is intuitive. To create a new Protocol, tap on Protocols, and then tap on the plus sign located at the top-right corner.

<p align="center">
<img src="https://github.com/trishalaneeraj/sensus/blob/master/Screenshots_for_Wiki/Make%20NP.png" width="150" align="middle" vspace="10px">
</p>

The following screen should show up. 

<p align="center">
<img src="https://github.com/trishalaneeraj/sensus/blob/master/Screenshots_for_Wiki/Make%20NP2.png" width="150" align="middle" vspace="10px">
</p>

On tapping on 'New Protocol', a list of options will appear. Select the 'Edit' option. 

<p align="center">
<img src="https://github.com/trishalaneeraj/sensus/blob/master/Screenshots_for_Wiki/NP%20Options.png" width="150" align="middle" vspace="10px">
</p>

The screen that would show up, will reveal the variety of ways in which the Protocol can be configured. Let us begin by renaming it to ProtocolWiki, simply by typing into the box.

<p align="center">
<img src="https://github.com/trishalaneeraj/sensus/blob/master/Screenshots_for_Wiki/Edit%20NP.png" width="150" align="middle" vspace="10px">
</p>

We now move on to the tab labelled 'Probes'. A [Probe](https://github.com/predictive-technology-laboratory/sensus/wiki/Probe), when enabled, allows information of a particular type to be collected from the device, using hardware sensors or user inputs. On tapping the tab, the screen shown below appears:

<p align="center">
<img src="https://github.com/trishalaneeraj/sensus/blob/master/Screenshots_for_Wiki/All%20Probes.png" width="150" align="middle" vspace="10px">
</p>

The red font colour implies that those Probes are not enabled, while green implies enabled. We will go ahead and tap on 'Compass' first.

<p align="center">
<img src="https://github.com/trishalaneeraj/sensus/blob/master/Screenshots_for_Wiki/Compass%20edit.png" width="150" align="middle" vspace="10px">
</p>

As we can see, this Probe is currently disabled. We can change that setting using a simple tap. Similarly, the Location Probe can be enabled.

<p align="center">
<img src="https://github.com/trishalaneeraj/sensus/blob/master/Screenshots_for_Wiki/Location%20Edit.png" width="150" align="middle" vspace="10px">
</p>

Now that we have created a new Protocol, and enabled the required Probes, we just need to configure our [Data Store](https://github.com/predictive-technology-laboratory/sensus/wiki/Data-Store), and finally run the Protocol.

# Starting and Stopping a Protocol
With our Protocol configured, we can go ahead and start it. This can be done on selecting the 'Start' option.

<p align="center">
<img src="https://github.com/trishalaneeraj/sensus/blob/master/Screenshots_for_Wiki/NP%20Options.png" width="150" align="middle" vspace="10px">
</p>

A consent form would show up, and you would be expected to type in the 4-digit number.
<p align="center">
<img src="https://github.com/trishalaneeraj/sensus/blob/master/Screenshots_for_Wiki/consent.png" width="150" align="middle" vspace="10px">
</p>

Our Protocol will start.

For stopping the Protocol that you have been running, tap on the Protocol name and select 'Stop' from the options menu that opens up. A prompt will ask you to confirm that you want to stop the Protocol, and the Protocol for stop running as soon as you tap on 'Yes'.

# Sharing and Loading a Protocol
 To share a Protocol, make sure that it is shareable. To make any Protocol shareable, go to the main Edit page and switch on the 'Shareable' feature.

Now, go back to the options for this Protocol and tap on 'Share'. Choose the medium(For example, via email, messenger) which you want to use to share your Protocol with somebody else. The available options will depend on the Applications that are installed on your smartphone. Note that not all media will support the .sensus files(the format in which Sensus Protocols can be shared) as an attachment.

To load a Protocol, open the chosen Application (the medium that was used for sharing the Protocol) on your phone. For example, if your colleague chose to share the Protocol with you via email, open the email app on your phone. Now open the received email and tap on the attachment. Confirm that you want to open it with Sensus. 


# Locking and Unlocking a Protocol
Go to the main Edit page on the Protocol and select the tab labeled 'Lock'. Next, you will be asked type in a password for this Protocol. Submit the password to make sure the the Protocol is password protected.

To unlock the Protocol, go back to the main Edit page. This time there will be an 'Unlock' tab. Hit the tab to unlock your Protocol. 