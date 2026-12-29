# Water well permits and well density, Platte River Basin, Wyoming

The Wyoming State Engineer's Office (SEO) well permits in the Platte River Basin, as published with the Wyoming Water Development Office's Platte River Basin Plan (2013). The data is an SEO extract dated 1 October 2010. The notebook maps active wells per square mile, follows permits decade by decade by use, tracks the spread of household wells around Cheyenne, Casper and Laramie, and checks how often wells sit on the most contamination-sensitive ground.

Project page: https://sandy9687.github.io/research/platte-well-density.html

## Scope

- **History to 2010.** The permits stop in October 2010. The SEO e-Permit system holds current records but could not be reached from the computer used here, so this is not today's count.
- **Wyoming part of the basin.** The basin plan's outline also takes in North Park, Colorado; only the 24,076 square miles in Wyoming are used.
- **Permits, not always wells.** 76% of active permits are reported as drilled.
- **Locations to about 400 m.** Many permits are placed at the centre of a 40-acre quarter-quarter section. That is fine at the 1 square mile scale used here, but not for any single property.
- **No names.** The source file holds applicant names. The notebook never reads those columns, and the outputs hold no names and no permit numbers.

## Main results

| Result | Value |
|---|---|
| Permits on file / active | 56,418 / 45,279 |
| Main use of active permits | Domestic 49%, stock 18%, monitoring 15%, irrigation 9%, other 7%, industrial 1%, municipal 1% |
| Active wells per 100 sq mi | Basin 188; Laramie County 503, Goshen 287, Natrona 218 |
| Square miles with any active well | 9,260 of 24,076 (38%) |
| Domestic permits filed 1970 to 2010 | 86% of all domestic permits |
| Domestic permits in a named subdivision | 2% in the 1970s, 18% in the 1990s, 55% in the 2000s |
| Permitted irrigation yield | Goshen 44%, Laramie 28%, Platte 19% of the basin total |
| Median depth to water, active wells | Laramie County 95 ft; Natrona 18 ft; Albany 16 ft |
| Domestic wells on the most sensitive third of the land | 48% (ratio 1.59) |

## Data

| Data | Source | Access |
|---|---|---|
| SEO well permits (`Wells_WSEO_PtRB`) | WWDO Platte River Basin Plan 2013, waterplan.state.wy.us | Public, no account |
| Aquifer sensitivity (`AqSens100PtRB`) | Same; from Hamerlinck and Arneson (1998), University of Wyoming | Public, no account |
| Basin, sub-basin and irrigation district outlines | Same | Public, no account |
| County outlines | US Census Bureau cartographic boundary files, 2020 | Public, no account |

## Run it

1. `pip install -r requirements.txt`
2. Run `platte_well_density.ipynb` from top to bottom. It downloads about 25 MB the first time and runs in about two minutes.

## Outputs

- `outputs/active_permits_by_use.csv`, `permits_by_decade_and_use.csv`, `domestic_permits_by_decade_county.csv`
- `outputs/county_density.csv`, `grid_1sqmi_active_wells.csv` (cell centre, counts per cell)
- `outputs/depth_level_yield_by_use.csv`, `irrigation_yield_by_county.csv`, `aquifer_sensitivity_shares.csv`
- `outputs/well_density_map.html`: interactive map
- `outputs/fig_*.png`: charts
