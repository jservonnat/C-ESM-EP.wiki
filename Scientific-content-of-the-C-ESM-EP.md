The C-ESM-EP provides a set of pre-defined atlases (collection of diagnostics) to evaluate a climate model. Those atlases are the results of working groups on different scientific thematics.

**Atmosphere: 6 atlases/pages (LMD)**
Those atlases are the same pages as the bias maps of the "LMDZ-patchwork" evaluation atlas.
First column is the climatology of the reference, and the other columns are the differences between the simulations and the reference (bias maps if the reference is an observational reference). It is based on the mechanism of the Atlas Explorer.
In those pages you will find:
- Surface ("Surface"-labeled pages) variables:
  * 2m air temperature: tas
  * Precipitation: pr
  * Latent and Sensible Heat Fluxes: hfls and hfss
  * Zonal and Meridional Wind Speed at 10m: uas and vas
  * Zonal and Meridional Wind stress: tauu and tauv
  * Relative Humidity at 2m: hurs
  * albedo at TOA and surface: albt and albs
  * Upward ShortWave (total and clear-sky): rsut, rsutcs
  * Upward LongWave (total and clear-sky): rlut, rlutcs,
  * Total Cloud Radiative Effect at TOA: crett
  * Cloud Radiative Effect on LongWave and ShortWave at TOA: crest, crelt
  * Cloud Radiative Effect on SW at Surafce: cress
- Standard pressure levels ("Std Press. Lev") variables:
  * ua, va, ta: zonal and meridional wind speed, and temperature on the column at 850 and 200mb
  * Geopotential Height (zg) at 500mb
- Global (Atmosphere Surface and Atmosphere Std Press. Lev.) or polar stereographic projections ("Polar"-titled atlases, both Surface and Std Press. Lev )
- Zonal means ("Atmosphere Zonal Means") lat/pressure sections:
  * ua, va: zonal and meridional wind speed
  * ta: temperaure
  * specific and relative humidity: hus, hur
- for annual mean (ANM), summer (JJA) and winter (DJF)

**Ocean: 4 atlases with the NEMO group**

NEMO General Diagnostics:
- Bias maps for:
  * Sea Surface Temperture (SST): tos
  * Sea Surface Salinity (SSS): sos
  * Sea Surface Height (SSH): zos
  * Precipitation - Evaporation: wfo
- for annual mean (ANM), summer (JJA) and winter (DJF)
- Mixed Layer Depth (mlotst):
  * climatology of De Boyer Montegut
  * full field of the simulations
  * on annual mean, DJF, JJA and annual Max for global and polar stereographic projections
- MOC Diagnostics:
  * Global, Atlantique, Pacific and Indian MOC
  * lat/depth sections
- Sea ice:
  * Sea ice concentration (sic) map (colors) of the simulation vs isocontour 15 of the reference (NSDIC by default)
  * sea ice thickness (sit) and sea ice volume (sic*sit), full field
- Zonal averages of 3D potential temperature (thetao) and salinity (so) per basin

NEMO T - S @depth (runs in parallel!):
- Bias maps for:
  * potential temperature (thetao) and salinity (so)
  * at 200m, 1000m and 2000m

NEMO zonal means:
- lat/depth sections of zonal averages
- Global, Atlantic, Pacific and Indian oceans
- potential temperature and salinity
- regridded both horizontally and vertically on the reference (WOA13_v2) 

NEMO PISCES:
- bias maps against WOA09
- Nitrates: NO3
- phosphate: PO4
- Silicate: Si
- Oxygen: O2
- at surface (first model level), 300, 1000 and 2500m at depth

**Land Surfaces: ORCHIDEE group**
climatologies, bias maps and model-model differences
Water, energy and carbon budget

**ENSO: CLIVAR diagnostics**

**Turbulent Air-Sea Fluxes:** 2 atlases Gainusa-Bogdan et al 2016, Hotelling Test

**Large scale Metrics:** parallel coordinates with PCMDI metrics package

**Tuning Metrics:** metrics on SST 50°S/50°N

**Atlas Explorer**
