# Electric van depot charging under curtailment notices

Numerical results for a modelled expansion of a London van depot. The tables compare the firm charging allocation required to meet every departure deadline under different notice arrangements. They also report how phase currents limit charging after a restriction.

## Reading the results

Start with [fleet requirements](table2.csv) and [feeder requirements](table3.csv). One unit guarantees one additional charger for half an hour. The 96 charger half-hours already guaranteed are excluded from the reported additions. Energy requests total 338.1 kWh for 49 modelled vans. The model covers 47 nights and 106 curtailment scenarios per night.

- [Timing](fleet_frontier.csv) gives the smallest additional allocation for each commitment horizon and maximum number of updates.
- [Seasonal service](service.csv) compares 488 background demand peaks, two for each of 244 sites. Each target is the highest admissible seasonal peak under ordinary notice and 20 additional units, optimised for that season alone. The retained fraction measures **peak background demand**. Vehicle energy requests stay fixed.
- [Phase currents](currents.csv) covers the 239 sites that retain both targets at 11 additional units. [Recovery](recovery.csv) shows how the next curtailment changes the starts after the first one.
- [Matched requests](matched_requests.csv) and [matched schedules](matched_control.csv) hold all vehicle return times fixed and redistribute energy among three vans.
- [Optimal timetables](optimal_timetables.csv) and [site results](optimal_sites.csv) give the two four-update schedules that attain 15 units under phase limits. Both use 23:00, 00:00 and 01:30. The fourth update can be at 22:00 or 01:00.

The [data dictionary](DATA_DICTIONARY.md) describes the files, units, identifiers and comparison groups. All CSV files use UTF-8. The checksums in [SHA256SUMS.txt](SHA256SUMS.txt) identify this version.

## Data and scope

UK Power Networks publishes the underlying records under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

- [Project Optimise Prime, Workstream 2](https://ukpowernetworks.opendatasoft.com/explore/assets/ukpn-optimise-prime/) provided depot records used to construct the load allowance, daily energy requests and availability estimates. Accessed 12 December 2026.
- [Smart Meter Consumption, Substation](https://ukpowernetworks.opendatasoft.com/explore/assets/ukpn-smart-meter-consumption-substation/) provided London Power Networks demand profiles for January–February and May–June 2026. Accessed 21 December 2026.

The study samples and rescales energy requests, aligns demand profiles by weekday with depot nights in May–June 2022, and evaluates schedules on a common 400 kVA reference feeder. The site codes denote demand profiles. Van numbers are model ranks. The routes, wiring and scenarios do not describe the actual operation of a particular substation.

This repository contains numerical results and documentation. The original meter files are available from the two sources above.
