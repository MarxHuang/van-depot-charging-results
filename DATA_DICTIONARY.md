# Field guide

The 22 CSV tables use commas as delimiters and full stops as decimal points. Night labels refer to the starting date in London. The clock runs from 13:30 to 08:30 the following morning. Half-hour index 0 starts at 13:30 and index 19 starts at 23:00. Blank update lists mean that no extra message is sent. Binary flags use 1 for yes and 0 for no.

Power is in kW, apparent power in kVA and energy in kWh. Electrical quantities marked p.u. are in per unit. The model uses a 400 kVA, 0.4 kV base. The maximum phase current is 1 p.u., minimum voltage is 0.95 p.u. and neutral rating is 0.810 times the square root of 3 in per unit.

## Notice arrangements and fleet data

The ordinary notice gives the start and duration of each restriction one hour in advance. Unless stated otherwise, a scheduled update confirms limits through the next 90 minutes. Updates arrive before charging starts are chosen. A cut can affect up to two half-hours per night between 23:00 and 06:00. Adjacent intervals form a single event. One unit of additional firm supply is one 3.45 kVA charger for a half-hour above the 96 units already firm.

| Table | Fields and interpretation |
| --- | --- |
| [table1](table1.csv) | For each case, minimum weighted occupancy exceeds maximum weighted capacity without at least one of the listed update times. Weights are dimensionless. Cases 2a–2c partition the possible allocations. |
| [table2](table2.csv) | Fleet sample, start step in minutes, total occupied intervals and hours, and additional units with ordinary notice, hourly updates from 23:00 or fleet-optimal update times. Partial final intervals count towards occupancy. The charge guarantee remains half-hourly even with 15-minute starts. |
| [table3](table3.csv) | Timetable and update times, minimum units for the fleet, maximum site minimum for balanced planning, and maximum site minimum for four-wire operation. The two network columns use the same 488 seasonal targets. Each site has one allocation and charging policy for both seasons. Each column allows separate optimisation. |
| [fleet_frontier](fleet_frontier.csv) | Horizon in minutes, permitted update count, lower bound and achieved allocation in units, actual update count and sending times. The last budget category allows an update at every decision. |
| [horizons](horizons.csv) | Minimum horizon in minutes for the specified schedule with at most one through five updates. All three schedules use 11 units. |
| [depot](depot.csv) | Derived limits by night and clock index. Allowance, base and gross import limits are in kVA. Spare and increment count charger positions. |
| [vans](vans.csv) | Model rank, earliest start, energy request, duration in minutes, number of occupied half-hours and outlet phase for the midpoint sample. |
| [lengths](lengths.csv) | Number of sessions by occupied length in half-hours. Common is the smaller count across the two samples. Minimum weighted occupancy is the contribution of a single session of that length under the comparison weights. |
| [matched_requests](matched_requests.csv) | Constructed comparison using the midpoint ranks as fixed vehicle labels. Release index, requested energy and occupied intervals in each fleet. The change is alternative minus base. All 49 release times and the common deadline are fixed. Only vans 4, 48 and 49 change requests. |
| [matched_control](matched_control.csv) | Additional units E and one feasible 14-entry allocation starting at 23:00 for each of the two matched fleets. The last field counts vehicle starts across all nights and scenarios. The four-update times are 22:00, 23:00, 00:00 and 02:00. The hourly series starts at 23:00. |

## Background demand and feeder operation

A profile is one season at one site. Each profile is scaled to a peak value while preserving the shape of the time series. Winter means January–February and summer means May–June. Phase labels A, B and C refer to the modelled outlets.

| Table | Fields and interpretation |
| --- | --- |
| [service](service.csv) | Site, season, reference peak, uncurtailed peak, gain over uncurtailed operation, peak at 11 units capped at the reference, retained fraction and recorded peak. The flag both_at11 refers to both reference peaks at a site. The flag recorded_served refers to one recorded profile at its own scale under balanced background load. |
| [gain_retention](gain_retention.csv) | Only the 85 profiles with a positive gain over uncurtailed operation. Gain fraction divides the retained increment by the reference increment. Peak fraction divides the retained peak by the whole reference peak. |
| [placements](placements.csv) | Firm chargers added in each half-hour for the two balanced allocations of 13 units. |
| [peak_steps](peak_steps.csv) | Winter and summer targets at site 6282, smallest allocations under ordinary notice and four fleet updates, and ceilings on additional firm chargers at 03:00 and 03:30. Only the summer peak changes. |
| [currents](currents.csv) | Original seasonal target, curtailed half-hours and maximum phase current in per unit before and after rescheduling at fixed outlets. Includes 478 profiles at the 239 sites that meet both targets at 11 units. |
| [starts](starts.csv) | Model rank, phase, energy, duration in minutes and start times with a silent or called restriction at 6282. Both scenarios use allocation B. |
| [power](power.csv) | Active chargers at each interval start, mean charging power and per-unit maxima of phase and neutral current and minimum voltage. Path 0 has no cut. Paths 9 and 10 describe the 03:00 cut on the night of 23 May and the 03:30 cut on the night of 18 June. |
| [imbalance](imbalance.csv) | Ratios of phase loads to the mean, charger counts per phase, maximum phase current, minimum voltage, neutral current and feasibility. All 28 splits place six chargers at 6282 at 03:30. |

## Recovery at site 6091

| Table | Fields and interpretation |
| --- | --- |
| [recovery](recovery.csv) | Path lists the cut times. Hour gives the local clock, n the active count and starts the number of new starts with their model ranks. Only the first cut occurs at the reference load. The second is an alternative scenario used when planning a response. |
| [recovery_margin](recovery_margin.csv) | Summer peak, total non-charging load, active chargers, number of splits and feasible splits, lowest attainable peak phase current, voltage and neutral extrema, and ceiling on additional firm chargers at 01:00. The low and high brackets vary only the summer peak at this site. |
| [recovery_splits](recovery_splits.csv) | Individual phase assignments and per-unit electrical results for each condition and active count in recovery_margin. The three counts sum to the number of active chargers. |
| [sensitivity](sensitivity.csv) | A fraction scales all 488 targets. The last row lowers only the summer peak at site 6091 to 252.83 kVA and keeps the other 487 targets fixed. Ordinary, regular and four give the largest site requirement with ordinary notice, best equally spaced four updates and optimally timed four updates. Improvement compares ordinary with optimised times. Further saving compares regular with optimised times. The final column counts sites meeting both scaled targets at 11 units. |

## Optimal times under phase limits

Each site has the same two target peaks as in table3. A timetable covers all sites, with one allocation and one policy per site for both seasons. At a 90-minute horizon only updates between 21:30 and 04:00 can add information to ordinary notice.

| Table | Fields and interpretation |
| --- | --- |
| [essential_times](essential_times.csv) | Budget in units and a single omitted update. Even with every other informative update, minimum weighted charger use exceeds maximum weighted capacity. Different rows use different weights. |
| [four_update_times](four_update_times.csv) | The 66 four-update timetables containing 23:00 and 01:30, both necessary at 15 units. For each excluded set, required and upper are weighted use and capacity at the same weights. Blank entries mark timetables with feasible schedules. |
| [optimal_timetables](optimal_timetables.csv) | Two optima at 15 units. Counts cover sites, profiles, combinations of profile, night and possible cut subsets, distinct nonzero phase count triples, and intervals of background load checked. The electrical bounds apply to these triples. Current and voltage errors are maximum absolute differences in per unit from OpenDSS at upper loads. |
| [optimal_sites](optimal_sites.csv) | Each line gives the local update times, site code, season, target peak in kVA, allocation used, number of curtailed half-hours in 47 nights, phase current maximum, minimum phase voltage, neutral current maximum (all per unit) and feasibility at the target. Units report a feasible allocation for the site, which need not be its individual minimum. |
