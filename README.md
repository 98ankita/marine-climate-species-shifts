<h1><strong>Thermal Habitat and Latitude-Dependent Occurrence of Pacific Hake Along the U.S. West Coast, 2005–2025</strong></h1>

**Results report (PDF):** [Pacific_Hake_Thermal_Habitat_Results.pdf](Pacific_Hake_Thermal_Habitat_Results.pdf)  
**Results summary (web):** [RESULTS.md](RESULTS.md)

Pacific hake (Merluccius productus) are a commercially important and highly mobile species along the U.S. West Coast. This project started with a fairly simple question: as ocean conditions get warmer, are hake shifting north?

The answer turned out to be less simple, which was actually more interesting.

**Research Question**

How do local temperature conditions relate to Pacific hake distribution across latitude along the U.S. West Coast?

The analysis focuses on both:

- Occurrence — whether hake were detected in a survey trawl
- Abundance — how much hake was caught when they were present

**Hypotheses**

**H1 — Temperature change**  
Ocean conditions became warmer over the 2005–2025 study period.

**H2 — Distribution shift**  
Pacific hake distribution shifted northward over time or during warmer conditions.

**H3 — Latitude-dependent thermal response**  
Warmer conditions are relatively more favorable for Pacific hake at northern latitudes than at southern latitudes.

**Why This Matters**

Marine species do not necessarily respond to changing temperatures by simply moving north every year.

Habitat responses can depend on depth, season, location, and local environmental conditions. For a mobile species like Pacific hake, looking only at average latitude could miss a more complicated thermal habitat relationship.

This project uses repeated fishery-independent survey data to look at that relationship at the individual trawl level.

**Data**

Data came from NOAA Fisheries FRAM survey records for the Groundfish Slope and Shelf Combination Survey.

Study period: 2005–2025

The cleaned survey dataset contained approximately:

- 13,131 satisfactory survey trawls
- 12,749 trawls with complete temperature, depth, location, and occurrence data
- 6,426 positive-catch trawls used in the abundance analysis

Haul-level survey data were joined with Pacific hake catch records using `trawl_id`.

For trawls where no Pacific hake catch record existed, satisfactory survey hauls were treated as non-detections after checking survey effort and catch metadata.

Abundance was standardized as:

CPUE = Pacific hake catch weight (kg) / area swept (ha)

**Approach**

The analysis was done in several stages.

**1. Data cleaning and validation**

- Filtered to satisfactory NOAA Groundfish survey trawls
- Aggregated catch records to one Pacific hake record per trawl
- Validated non-detections
- Checked missing values and survey effort
- Calculated Pacific hake CPUE in kg/ha

**2. Survey coverage**

Survey latitude coverage was checked by year to make sure an apparent distribution shift was not simply caused by the survey moving farther north or south.

The northern and southern survey boundaries were fairly stable across the study period.

**3. Distribution trends**

Hake distribution was summarized using:

- Median latitude of hake-positive trawls
- Latitude relative to the annual survey center
- CPUE-weighted latitude

These metrics were used to look for a long-term directional shift.

**4. Temperature and depth**

Bottom temperature measured at the trawl gear was strongly related to depth.

Because of that, raw temperature and depth could not be interpreted independently very well.

A nonlinear spline model was used to estimate the temperature normally expected at a given depth.

A new variable was then calculated:

Depth-adjusted temperature = observed temperature − expected temperature at that depth

Positive values mean the trawl was warmer than typical for that depth. Negative values mean it was cooler.

This should be interpreted as a local thermal anomaly relative to depth, not as a climate-change anomaly.

**5. Occurrence model**

Pacific hake presence/absence was modeled using logistic regression with:

- Depth-adjusted temperature
- Nonlinear temperature response
- Latitude
- Nonlinear depth
- Year
- Survey timing / season
- Temperature × latitude interaction

Uncertainty was also adjusted for clustering among trawls from the same survey year.

**6. Abundance model**

For trawls where hake were present, abundance was modeled separately.

Raw CPUE was extremely right-skewed, so CPUE was log-transformed before modeling.

The abundance model used a similar temperature, latitude, depth, year, and season structure.

**Results**

**H1 — Did survey temperatures steadily increase?**

Not clearly.

Gear-level temperatures varied substantially among years, but there was no simple, steady warming trend across 2005–2025.

More importantly, gear temperature is a local habitat measurement rather than an independent long-term climate dataset.

Because of that, this analysis does not make a claim that the study period itself represents a measured long-term ocean warming trend.

**H2 — Did Pacific hake steadily shift north?**

No clear long-term northward shift was detected.

Both median detection latitude and CPUE-weighted latitude showed substantial year-to-year variation.

There were periods when hake were concentrated farther north and periods when they were farther south, but no consistent northward progression across the full study period.

Simple descriptive trend estimates were actually slightly southward.

So the original idea of:

> warmer years → steadily more northern hake

was not supported.

**H3 — Does the temperature relationship change with latitude?**

Yes, for occurrence.

This ended up being the strongest result in the project.

The effect of depth-adjusted temperature on Pacific hake occurrence changed substantially across latitude.

At southern locations, warmer-than-expected conditions were associated with lower predicted hake occurrence.

Moving north, that relationship became progressively more positive. At northern locations, warmer-than-expected conditions were associated with higher predicted occurrence.

After controlling for nonlinear depth, season, year, and year-level clustering, the temperature × latitude interaction remained supported:

β = 0.0577, p = 0.0023

So temperature appears to affect hake habitat differently depending on where along the coast the fish are located.

**What about abundance?**

The abundance results were weaker.

Initial models suggested that the negative abundance response to warm conditions became weaker farther north.

However, after controlling for survey seasonality and year-level dependence, the temperature × latitude interaction was no longer statistically supported:

β = 0.0196, p = 0.233

The abundance model explained about 16% of variation in log-CPUE.

So the strongest evidence is about where hake are likely to occur, not how large the aggregation will be once hake are present.

**Main Takeaway**

Pacific hake did not show a simple long-term northward distribution shift from 2005–2025.

What did emerge was a strong latitude-dependent thermal habitat relationship.

Warmer-than-expected local conditions were relatively more favorable for Pacific hake occurrence farther north in the survey range.

That suggests temperature may help shape the spatial suitability of hake habitat even when the population does not show a clean, directional northward shift over time.

**Limitations**

- Gear-level temperature measures local conditions at the time and depth of each trawl; it is not a long-term climate anomaly
- This analysis identifies associations between habitat conditions and hake distribution, not climate causation
- The NOAA survey covers the U.S. West Coast and does not represent the full Pacific hake range into Canada
- Pacific hake are highly mobile and their distribution may also depend on prey, ocean circulation, age structure, migration timing, and other ecological variables not included here
- Trawl observations also have spatial dependence that is only partly addressed by the current modeling approach
- Abundance remains highly variable even after standardizing survey effort

**Conclusion**

The original expectation was that warming might produce a visible northward shift in Pacific hake distribution.

That simple pattern was not present.

Instead, the analysis found something more local: the relationship between temperature and hake occurrence changes with latitude.

Warmer-than-expected habitat appears less favorable in the southern part of the survey range and relatively more favorable farther north.

The result does not demonstrate a climate-driven range shift, but it does show a clear temperature-sensitive spatial habitat relationship that could matter as ocean conditions continue to change.
