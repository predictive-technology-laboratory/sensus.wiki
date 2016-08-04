There are two variations of location probe within Sensus. One takes a periodic reading (Polling Location Probe), and one listens continuously for location changes (Listening Location Probe). The configuration is the same as for [[Polling|Polling Probe#configuration]] and [[Listening|Listening Probe#configuration]] Probes, respectively. Anonymization is identical for the Polling and Listening Location Probes, as they emit data in the same format (coordinate locations).

# Data and Anonymization
In addition to what is defined for [[Probes|Probe#data-and-anonymization]], Location Probes generate data with the following fields and [[anonymizers|Privacy and Anonymization#anonymization]]:

* `Accuracy`:  Meters +/- that the reading is accurate to.
* `Latitude`:  Latitude coordinate, measured in decimal degrees north and south of the equator per the WGS 1984 datum. Anonymizers:  `Omit`, `Round to Tenths`, `Round to Hundredths`, `Round to Thousandths`.
* `Longitude`:  Longitude coordinate, measured in decimal degrees west and east of the prime meridian per the WGS 1984 datum. Anonymizers:  `Omit`, `Round to Tenths`, `Round to Hundredths`, `Round to Thousandths`.

For example, rounding the latitude/longitude location 38.64/-78.35 to tenths produces 38.6/-78.4, reducing spatial fidelity by approximately 4 miles. Similarly, rounding to hundredths will reduce spatial fidelity by approximately 0.4 miles, and rounding to thousandths will reduce spatial fidelity by approximately 0.04 miles (200 feet).