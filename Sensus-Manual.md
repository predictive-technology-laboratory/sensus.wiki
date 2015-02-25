# Primary Components
The Sensus system is made up of the following primary components:

* [[Probe]]:  A Probe collects data from the device. For example, Sensus contains Probes for many of the hardware sensors. Sensus also contains Probes that can prompt the user for information, which is supplied via speech or textual input.

* [[Local Data Store]]:  A Local Data Store periodically transfers data from running Probes' in-memory storage to the device's non-volatile storage (e.g., a flat file).

* [[Remote Data Store]]:  A Remote Data Store periodically transfers data from the device's non-volatile storage to a remote storage system (e.g., Amazon's Simple Storage Service).

* [[Protocol]]:  A Protocol is a container for a set of Probes, a Local Data Store, and (optionally) a Remote Data Store. A Protocol essentially defines a plan for collecting and storing data collected from a device.

# The Main Screen

# Walk-Through:  Creating a Protocol to Monitor Location and Compass Heading