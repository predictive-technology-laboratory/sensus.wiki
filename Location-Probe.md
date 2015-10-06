There are two variations of location probe within Sensus. One takes a periodic reading (Polling Location Probe), and one listens for location changes (Listening Location Probe). The configuration is the same as for [[Polling|Polling Probe#configuration]] and [[Listening|Listening Probe#configuration]] Probes, respectively.

# Anonymization
Anonymization is identical for these Probes, as they emit the same data (coordinate locations). In addition to anonymizers defined for [[Probes|Probe#anonymization]], Location Probes define the following fields and anonymizers:

* `Latitude`:  Latitude coordinate, measured in decimal degrees north and south of the equator per the WGS 1984 datum. Anonymizers:  `Omit`, `Round to Tenths`, `Round to Hundredths`, `Round to Thousandths`
* `Longitude`:  Longitude coordinate, measured in decimal degrees west and east of the prime meridian per the WGS 1984 datum. Anonymizers:  `Omit`, `Round to Tenths`, `Round to Hundredths`, `Round to Thousandths`

For example, rounding the latitude-longitude pairs to tenths will reduce fidelity by approximately 9 miles; similarly, hundredths will reduce fidelity by approximately 1 mile, and thousandths will reduce fidelity by approximately 0.1 miles (500 feet).