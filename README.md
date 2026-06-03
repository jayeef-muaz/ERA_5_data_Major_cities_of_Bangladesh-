# ERA_5_data_Major_cities_of_Bangladesh-
### Source
European Centre for Medium-Range Weather Forecasts (ECMWF)
Copernicus Climate Data Store (CDS)
https://cds.climate.copernicus.eu

### Dataset
ERA5 hourly data on single levels from 1940 to present
Product type: Reanalysis
Spatial resolution: 0.25° x 0.25°
Temporal resolution: Hourly
Time period: January 2018 – December 2024

### Extraction Method
Data were extracted as point values at the nearest ERA5 grid point 
to each station's latitude and longitude coordinates using the 
CDS API (cdsapi Python library). Data were downloaded in NetCDF 
format and converted to CSV for model input.

### Variables Extracted

| Column                              | Unit     |
|-------------------------------------|----------|
| Time (UTC)                          | datetime |
| Year                                | -        |
| Month                               | -        |
| Date                                | -        |
| Hour                                | -        |
| Precip (mm)                         | mm       |
| Temp (°C)                           | °C       |
| Dewpoint (°C)                       | °C       |
| Surface Pressure (hPa)              | hPa      |
| Cloud Cover (oktas)                 | oktas    |
| Wind Speed (kt)                     | knots    |
| Wind Direction (°)                  | degrees  |
| Total Column Rain Water (mm)        | mm       |
| Convective Inhibition (J/kg)        | J/kg     |
| CAPE (J/kg)                         | J/kg     |
| Relative Humidity (%)               | %        |
| Surface Net Solar Radiation (W/m²)  | W/m²     |
| 1hr ago rain (mm)                   | mm       |
| 3hr ago rain (mm)                   | mm       |
| Temp (K)                            | K        |

Total records per file: ~61,368 hourly timesteps 
(January 2018 – December 2024)
