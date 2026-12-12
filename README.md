# Weathering the Storm: FEMA Aid for Homeowners and Renters After Hurricane Harvey Analysis

<img width="1200" height="804" alt="STORM-HARVEY" src="https://github.com/user-attachments/assets/0da721ec-c12a-4ae0-82ea-886c6ab5a894" />

## Purpose
This repository examines the difference between the amoungt of IHP compensation between homeowners and renters after Hurricane Harvey. FEMA's Individuals and Households Program (IHP) helps eligible residents recover by providing assistance for housing and other disaster-related needs not covered by insurance. FEMA Individuals & Households Program Approved $1,656,898,380.50 dollars to registrants affected by the hurricane. While both renters and homeowners can apply for IHP assistance, this analysis examines how payouts differ between the two groups.

# Question
Given PPFVL is the same, how does renter/owner status affect FEMA payout after Hurricane Harvey?

## Overview
Statistical analysis that uses a log-transformed linear model. The FEMA IHP payouts were modeled with an ordinary least squares (OLS) linear regression on the log scale. Both IHP payouts and personal property FEMA-verified losses (PPFVL) are both very right-skewed showing that most households receive modest IHP amounts for personal property loss while a few receive very large ones.

```{r}
harvey-fema-owner-renter-gap
└─── .quarto
└─── docs
└─── reports
    └───blog-post.qmd 
└─── README.md
└─── scratch
└─── _quarto.yml 
└───.gitignore
    └───data
```

## Data Access

**FEMA Individuals and Households Program (IHP) Registrants Data**

This dataset contains non-identifiable records of households that applied for FEMA's Individuals and Households Program (IHP) following federally declared disasters. It includes information on applicant characteristics, housing status, reported losses, and disaster assistance provided through Housing Assistance (HA) and Other Needs Assistance (ONA). This dataset was filtered to only include the Huricane Harvey (disaster code: 4332) registrants. The original data comes from the FEMA Open Dataset Database: https://www.fema.gov/openfema-data-page/individual-assistance-housing-registrants-large-disasters-v1

*Source: Li, S., Pi, Y., & Retchless, D. (2026). disaster_4332.csv. Gulf of Mexico Research Initiative Information and Data Cooperative (GRIIDC). https://data.griidc.org/data/O1.x158.000:0004*

**TIGER/Line Shapefiles**

This dataset contains the shapefiles filtered to only include the Texas zipcodes and census tract information. 

*Source: U.S. Census Bureau. (2026). TIGER/Line shapefiles. U.S. Department of Commerce. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html*

## Author
Nina Berry: https://github.com/nberry18 

## References
*Federal Emergency Management Agency. Individual Assistance housing registrants – large disasters (Version 1). OpenFEMA. https://www.fema.gov/openfema-data-page/individual-assistance-housing-registrants-large-disasters-v1*

*Harwood, K. W. H. (2026). The impact of natural disasters on rental markets: Heterogeneous effects, rental subsidies, and equity in disaster recovery. Journal of Urban Economics, 153, 103862. https://doi.org/[DOI]*

*Li, S., Pi, Y., & Retchless, D. (2026). disaster_4332.csv. Gulf of Mexico Research Initiative Information and Data Cooperative (GRIIDC). https://data.griidc.org/data/O1.x158.000:0004*

*National Environmental Satellite, Data, and Information Service. (2024, August 26). Hurricane Harvey: A look back seven years later. National Oceanic and Atmospheric Administration. https://www.nesdis.noaa.gov/news/hurricane-harvey-look-back-seven-years-later*

*National Low Income Housing Coalition. (2019, August 21). Hurricane impact: Harvey [Fact sheet]. https://nlihc.org/sites/default/files/Hurricane-Impact-Harvey.pdf*

*U.S. Census Bureau. (2026). TIGER/Line shapefiles. U.S. Department of Commerce. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html*
