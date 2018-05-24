# Princeton Census & Eviction Data
* Alternate Names: Eviction Lab
* File Name: block_groups_EL_mod.csv
* Database Name:
* Original Source File Name: block-groups.csv

### geometry-type: N/A
GEOID field correlates to GEOID field in the census_blockgroups boundary file.

### aggregate by: N/A - data already aggregated to census_blockgroups

## Data Details

| Field Name  | Alternate Name | Description | Data Usage |
| ------------- | ------------- | ------------- | ------------- |
GEOID  |  |  |  |
year  |  |  |  |
name  |  | blockgroup code |  |
parent_location  |  |  |  |
population  |  |  |  |
poverty_rate  |  |  |  |
pctrenter_occupied  |  | % renter occupied |  |
Median_gross_rent  |  |  |  |
median_household_income  |  |  |  |
median_property_value  |  |  |  |
rent_burden  |  |  |  |
pct_white  |  | % white |  |
pct_af_am  |  |  |  |
pct_hispanic  |  |  |  |
pct_am_ind  |  |  |  |
pct_asian  |  |  |  |
pct_nh_pi  |  |  |  |
pct_multiple  |  |  |  |
pct_other  |  |  |  |
renter_occupied_households  |  |  |  |
eviction_filings  |  |  |  |
evictions  |  |  |  |
eviction_rate  |  |  |  |
eviction_filing_rate  |  |  |  |
imputed  |  |  |  |
subbed  |  |  |  |

## Source Details
_NEED link from Katy_

## Source Notes
csv used instead of geojson due to better field names and duplication of blockgroup geometries being unnecessary. csv has multiple years listed per GEOID

## Processing Notes
csv field names changed from downloaded file, dashes (-) replaced with underscores (_) by Lynn Morgan