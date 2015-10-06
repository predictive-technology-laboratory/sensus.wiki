There are two variations of location probe within Sensus. One takes a periodic reading (Polling Location Probe), and one listens for location changes (Listening Location Probe). The configuration is the same as for [[Polling|Polling Probe#configuration]] and [[Listening|Listening Probe#configuration]] Probes, respectively.

# Anonymization
Anonymization is identical for these Probes, as they emit the same data (coordinate locations). In addition to anonymizers defined for [[Probes|Probe#anonymization]], Location Probes define the following anonymizers:

* `Latitude`:  Omit, Round to Tenths, Round to Hundredths, Round to Thousandths
* `Longitude`:  Omit, Round to Tenths, Round to Hundredths, Round to Thousandths

For example, rounding the latitude-longitude pairs to tenths will reduce fidelity by approximately 9 miles; similarly, hundredths will reduce fidelity by approximately 1 mile, and thousandths will reduce fidelity by approximately 0.1 miles (500 feet).