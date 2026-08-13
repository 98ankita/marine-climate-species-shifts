# Results Summary

**Companion report for readers who do not want to open the notebook.**

Full PDF version (recommended for sharing):  
[`Pacific_Hake_Thermal_Habitat_Results.pdf`](Pacific_Hake_Thermal_Habitat_Results.pdf)

---

## Research question

How do local temperature conditions relate to Pacific hake (*Merluccius productus*) distribution across latitude along the U.S. West Coast?

- **Occurrence** — whether hake were detected in a survey trawl  
- **Abundance** — how much hake was caught when present  

## Hypotheses

| ID | Hypothesis | Result |
|----|------------|--------|
| **H1** | Ocean conditions became warmer over 2005–2025 | **Not clearly supported** |
| **H2** | Pacific hake distribution shifted northward | **Not supported** |
| **H3** | Warmer conditions are more favorable farther north | **Supported for occurrence** |

## Sample sizes (final modeling dataset)

- ~13,131 satisfactory survey trawls  
- ~12,749 trawls with complete temperature, depth, location, and occurrence data  
- 6,426 positive-catch trawls used in the abundance analysis  
- Study period: **2005–2025**

## Key model results

| Model | Result | Estimate |
|-------|--------|----------|
| Occurrence: temperature × latitude | Supported | β = **0.0577**, p = **0.0023** |
| Abundance: temperature × latitude | Not supported (final model) | β = **0.0196**, p = **0.233** |
| Abundance model fit | Modest | R² ≈ **0.15** (n = 6,426) |

---

## Figures

### Survey coverage

![Survey latitude coverage by year](figures/01_survey_coverage.png)

*Figure 1. Annual survey latitude range and median survey latitude. Coverage remains broadly stable from 2005–2025.*

### Distribution trends (H2)

![Distribution trends](figures/02_distribution_trends.png)

*Figure 2. Median and CPUE-weighted hake latitudes, plus latitude relative to the annual survey center. No consistent northward shift.*

![Presence maps](figures/06_presence_maps.png)

*Figure 3. Pacific hake detections in satisfactory survey trawls (grey = absent; blue = present).*

### Temperature and depth (H1)

![Temperature vs depth](figures/03_temperature_vs_depth.png)

*Figure 4. Gear temperature declines with depth; expected temperature-at-depth used to build depth-adjusted temperature.*

![Annual depth-adjusted temperature](figures/04_annual_depth_adj_temp.png)

*Figure 5. Annual mean depth-adjusted gear temperature. Year-to-year variation is large; no clear steady warming trend.*

### Latitude-dependent occurrence response (H3)

![Occurrence by temperature and latitude](figures/05_occurrence_temp_by_latitude.png)

*Figure 6. Empirical occurrence rates by depth-adjusted temperature, stratified by latitude band. The relationship becomes more positive farther north.*

---

## Main takeaway

Pacific hake did **not** show a simple long-term northward distribution shift from 2005–2025.

What did emerge was a **latitude-dependent thermal habitat relationship**: warmer-than-expected local conditions were relatively more favorable for Pacific hake **occurrence** farther north in the survey range.

The strongest evidence is about **where** hake are likely to occur, not how large the aggregation will be once hake are present.

## Limitations

- Gear temperature is a local habitat measure, not a long-term climate anomaly  
- Results are associations, not climate causation  
- Survey covers the U.S. West Coast, not the full range into Canada  
- Prey, circulation, age structure, and migration timing are not modeled here  
- Spatial dependence is only partly addressed  
- Abundance remains highly variable after effort standardization  

---

## Data sources

**Primary survey data**  
NOAA Fisheries / Northwest Fisheries Science Center (NWFSC), Fishery Resource Analysis and Monitoring (FRAM) Division — Groundfish Slope and Shelf Combination Survey haul and catch records.  
Local files: `data/raw/Haul.csv`, `data/raw/Catch.csv`

**Supplementary occurrence data**  
Ocean Biodiversity Information System (OBIS) — Pacific hake extract for early exploration (`data/raw/pacific_hake_obis_2005_2025.tsv`)  
https://obis.org

**Species / nomenclature**  
World Register of Marine Species (WoRMS) — *Merluccius productus* (Ayres, 1855)  
https://www.marinespecies.org

## References

1. Ayres, W. O. (1855). Description of new fishes from California. *Proceedings of the California Academy of Sciences*. (Original description context for *Merluccius productus*.)
2. Methot, R. D., Dorn, M. W., and subsequent authors. Pacific hake / Pacific whiting stock assessment reports. NOAA Fisheries / Pacific Fishery Management Council.
3. NOAA Fisheries Northwest Fisheries Science Center. West Coast Groundfish Bottom Trawl Survey methods and data documentation. NWFSC FRAM.
4. Ocean Biodiversity Information System (OBIS). https://obis.org
5. Perry, A. L., Low, P. J., Ellis, J. R., & Reynolds, J. D. (2005). Climate change and distribution shifts in marine fishes. *Science*, 308(5730), 1912–1915. https://doi.org/10.1126/science.1111322
6. Pinsky, M. L., Worm, B., Fogarty, M. J., Sarmiento, J. L., & Levin, S. A. (2013). Marine taxa track local climate velocities. *Science*, 341(6151), 1239–1242. https://doi.org/10.1126/science.1239352
7. Poloczanska, E. S., et al. (2013). Global imprint of climate change on marine life. *Nature Climate Change*, 3, 919–925. https://doi.org/10.1038/nclimate1958
8. World Register of Marine Species Editorial Board. *Merluccius productus* (Ayres, 1855). https://www.marinespecies.org

---

For the full narrative write-up, see [`README.md`](README.md).  
For the analysis code, see [`01_pacific_hake_data_exploration.ipynb`](01_pacific_hake_data_exploration.ipynb).
