# Project Proposal

## Project Name
Emergency Department Forecasting and Optimization

## Team Information
Team: Group 2

* Rogelio "Anthony" Tovar
   * Email: rtovar3@angelo.edu
   * Phone Number: 325 725 8308
* Virgil Rogers
   * Email: vrogers4@angelo.edu
   * Phone Number: 817 320 4788

## Project Repo
https://github.com/tovarrog24/Emergency-Department-Volume-and-Capacity

Repository layout:

* `dataset/` – data files (`ED.csv`)
* `code/` – notebooks (`exploration.ipynb`, `regression.ipynb`, ...)

## Project Description
Emergency departments (EDs) are where demand for hospital care is least predictable and most visible. When an ED sees more patients than its treatment stations can handle, wait times grow and care suffers. The goal of this project is to use California's *Emergency Department Volume and Capacity* data to find out which hospitals carry the heaviest ED load, how that load relates to hospital size and type, and where it is growing. We will measure ED usage with total visits and with ED burden, which the data publisher defines as ED visits per available treatment station. We will then use regression, classification, clustering, and geographic and trend analysis to explain and predict that burden. The intended benefit is a data-driven way for planners and hospital administrators to see which facilities and regions most need added ED capacity, so resources go where demand is highest.

## Dataset
Name: Emergency Department Volume and Capacity, 2021–2023

Source: Data.gov (https://catalog.data.gov/dataset/emergency-department-volume-and-capacity), published by the California Department of Health Care Access and Information (HCAI), Healthcare Analytics Branch. First published September 28, 2023, last updated November 7, 2025, licensed CC-BY. The dataset was found on Data.gov by Anthony Tovar.

Purpose (per the publisher): to report the ratio of ED encounters to ED treatment stations as a measure of ED burden, broken down by health-related condition.

Size: one CSV file with 12,849 rows and 18 features. Each row is one hospital in one year for one diagnosis category, so the file covers 297 hospitals in 53 California counties, 757 hospital-years, and 17 categories (16 conditions plus "All ED Visits") for 2021, 2022, and 2023.

Numerical features (7):

| Feature | Type | Range |
|---|---|---|
| `year` | Discrete | 2021–2023 |
| `Tot_ED_NmbVsts` (total ED visits) | Count | 511–146,799 |
| `EDStations` (ED treatment stations) | Count | 1–114 (17 missing) |
| `EDDXCount` (visits in the row's category) | Count | 0–146,799 |
| `LATITUDE` | Continuous | 32.62–41.77 |
| `LONGITUDE` | Continuous | −124.20 to −114.60 |
| `Visits_Per_Station` (`EDDXCount / EDStations`) | Continuous ratio | 0–4,714 (17 missing) |

Categorical features (11):

| Feature | Category type | Values |
|---|---|---|
| `oshpd_id` | Nominal (facility identifier) | 297 IDs |
| `FacilityName2` | Nominal | 315 names (some hospitals renamed) |
| `CountyName` | Nominal | 53 counties |
| `system` | Nominal | 31 health systems plus "N/A" (no system) |
| `LICENSED_BED_SIZE` | Ordinal | 1-49, 50-99, 100-149, 150-199, 200-299, 300-499, 500+ |
| `HospitalOwnership` | Nominal | Government, Investor Owned, Nonprofit |
| `UrbanRuralDesi` | Ordinal | Urban, Rural, Frontier |
| `TEACHINGDesignation` | Binary | Teaching, Non-Teaching |
| `Category` | Nominal | All ED Visits, Active COVID-19, Asthma, Cancer, Cardiac, COPD, COVID-19 History, Diabetes, Homeless, Hypertension, Mental Health, Obesity, Pneumonia, Respiratory, Sepsis, Stroke, Substance Abuse |
| `PrimaryCareShortageArea` | Binary | Yes, No |
| `MentalHealthShortageArea` | Binary | Yes, No |

Known challenges: (1) the long format repeats hospital-level values 17 times per hospital-year, so hospital-level analysis requires de-duplication; (2) the condition categories overlap and do not sum to total visits; (3) only three years are available, which limits forecasting; (4) the data has no population or injury data, so per-capita rates would require enrichment from an outside source.

## Project Details
We will first build a hospital-year table (757 rows) and the derived feature `ED_Burden = Tot_ED_NmbVsts / EDStations`, then work through the learning tasks below. This list will be updated as later assignments are released.

1. Regression – predict hospital usage: predict annual total ED visits from licensed bed size, ED stations, ownership, teaching status, urban/rural designation, and location. This answers which hospitals are used most and how strongly usage depends on hospital size.
2. Regression – predict ED burden: predict visits per station from the same facility features to identify EDs operating above the load expected for hospitals like them.
3. Classification – teaching designation: classify whether a hospital is teaching or non-teaching from bed size, ED stations, visit volume, and location.
4. Classification – shortage areas: predict whether a hospital is in a mental health or primary care shortage area from location, bed size, and its diagnosis mix (for example, the share of mental health and substance abuse visits).
5. Clustering – hospital demand profiles: group hospitals with k-means on burden and diagnosis mix (each condition's share of visits) to find types of EDs with similar demand, and identify the most critical hospitals in each county.
6. Geographic density – regional patterns: map ED visit volume, burden, and condition mix by county and location (heat map/density plot) to show which areas carry the most ED demand and of what type.
7. Trend analysis and forecasting – growth: measure 2021–2023 change in visits and burden for hospitals present in all three years, flag areas that are growing, slowing, or stable, and project which hospitals are most likely to need more ED stations. We will state the limits of a three-year series in our results.

## References
Bamezai, A., Melnick, G., & Nawathe, A. (2005). The cost of an emergency department visit and its relationship to emergency department volume. *Annals of Emergency Medicine, 45*(5), 483–490. https://doi.org/10.1016/j.annemergmed.2004.08.029

California Department of Health Care Access and Information. (2025). *Emergency department volume and capacity, 2021–2023* [Data set]. Data.gov. https://catalog.data.gov/dataset/emergency-department-volume-and-capacity

Goodwin, R., Parikh, S., Hendrix, C., Norris, B., & Cheruvu, M. (2024). Trauma research funding: An emergency in emergency care. *Cureus, 16*(8), e67748. https://doi.org/10.7759/cureus.67748

Hoot, N. R., & Aronsky, D. (2008). Systematic review of emergency department crowding: Causes, effects, and solutions. *Annals of Emergency Medicine, 52*(2), 126–136. https://doi.org/10.1016/j.annemergmed.2008.03.014

Jones, S. S., Thomas, A., Evans, R. S., Welch, S. J., Haug, P. J., & Snow, G. L. (2008). Forecasting daily patient volumes in the emergency department. *Academic Emergency Medicine, 15*(2), 159–170. https://doi.org/10.1111/j.1553-2712.2007.00032.x

McConville, S., & Lee, H. (2008). *Emergency department care in California: Who uses it and why?* (California Counts, Vol. 10, No. 1). Public Policy Institute of California. https://www.ppic.org/wp-content/uploads/CC_808SMCC.pdf

Woolard, R., Degutis, L. C., Mello, M., Rothman, R., Cherpitel, C. J., Post, L. A., Hirshon, J. M., Haukoos, J. S., & Hungerford, D. W. (2009). Public health in the emergency department: Surveillance, screening, and intervention—Funding and sustainability. *Academic Emergency Medicine, 16*(11), 1138–1142. https://doi.org/10.1111/j.1553-2712.2009.00550.x