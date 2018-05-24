# Retail Grocery Locations
* Alternate Names: Retail Locations / Grocery Stores / Convenience Stores and Gas Stations
* File Name:retail_locations.geojson
* Database Name: 
* Original Source File Name: Retail.csv

### geometry-type: "Point"

### aggregate by: rlis_neighborhood, census_blockgroup

## Data Details

| Field Name  | Alternate Name | Description | Data Usage |
| ------------- | ------------- | ------------- | ------------- |
company_na  | company_name |  |  |
address  |  |  |  |
city  |  |  |  |
state  |  |  |  |
zip_code  |  |  |  |
county  |  |  |  |
sic_code_2  | location_type | text description of location type, ie Grocers-Retail or Convenience Stores |  |

*Other fields not being utilized at this time.

## Source Details
accessed through library

## Source Notes
ReferenceUSA

## Processing Notes
Original source csv imported (EPSG:4326, WGS84) into QGIS as shp file then converted shp to geojson using ogr2ogr (-t_srs 'EPSG:4326') by Lynn Morgan