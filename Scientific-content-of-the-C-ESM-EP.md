The C-ESM-EP provides a set of pre-defined atlases (collection of diagnostics) to evaluate a climate model. Those atlases are the results of working groups on different scientific thematics.

The C-ESM-EP comprises a collection of atlases/diagnostics for:
- the **[atmosphere](https://github.com/jservonnat/C-ESM-EP/wiki/Scientific-content-of-the-C-ESM-EP#atmosphere-6-atlasespages-lmd)**
- the **[oceans: blue, white and green](https://github.com/jservonnat/C-ESM-EP/wiki/Scientific-content-of-the-C-ESM-EP#ocean-4-atlases-with-the-nemo-group)**
- the **[land surfaces](https://github.com/jservonnat/C-ESM-EP/wiki/Scientific-content-of-the-C-ESM-EP#land-surfaces-orchidee-group)**
- **[ENSO](https://github.com/jservonnat/C-ESM-EP/wiki/Scientific-content-of-the-C-ESM-EP#enso-clivar-diagnostics)**
- the **[air-sea fluxes](https://github.com/jservonnat/C-ESM-EP/wiki/Scientific-content-of-the-C-ESM-EP#turbulent-air-sea-fluxes-gainusa-bogdan-et-al-2016-and-hotelling-test-optional-atlas)**
- the **monsoons**
- **[evaluation](https://github.com/jservonnat/C-ESM-EP/wiki/Scientific-content-of-the-C-ESM-EP#large-scale-metrics-parallel-coordinates-with-pcmdi-metrics-package) and [tuning metrics](https://github.com/jservonnat/C-ESM-EP/wiki/Scientific-content-of-the-C-ESM-EP#tuning-metrics-metrics-on-sst-50s50n)**

The content of the atlases is detailed in this page.

------
***Reminders on the directory structure (where the atlas directories actually are):***

The comparison directory **standard_comparison** is located in ${my_cesmep_workdir}/standard_comparison ([see here how to run it](https://github.com/jservonnat/C-ESM-EP/wiki/The-C-ESM-EP-in-a-nutshell)).

The atlas modules are located in this directory. The atlas modules are directories and they contain:
- a parameter file ${atlas_module}/params_${atlas_module}.py; the user controls the content of the atlas from this parameter file (see the page on [Atlas Explorer](https://github.com/jservonnat/C-ESM-EP/wiki/Using-Atlas-Explorer) for a general review of the functionalities accessible from the parameter file; have a look, there are many things you can do!)
- error, output and log files (also the last.out and climaf.log files produced by CliMAF)

If you don't need an atlas in your comparison (as well as on the frontpage), simply remove the directory.
Inversely, you can add an atlas to your comparison by copying the atlas directory in your comparison directory ([see here how to add your own atlas directory](https://github.com/jservonnat/C-ESM-EP/wiki/Add-your-own-diagnostic-to-the-C-ESM-EP)).

------

### Start with the frontpage
See [here the front page of the **standard comparison**](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/C-ESM-EP_standard_comparison.html) for an example of use of the C-ESM-EP.

_Send an e-mail to the contact ([bottom of the home page](https://github.com/jservonnat/C-ESM-EP/wiki)) if the page is not accessible._


We will now detail the content of the pages in the following.


### Atmosphere: 6 atlases/pages (LMD)
The atlases are the same pages as the bias maps of the "LMDZ-patchwork" evaluation atlas.
First column is the climatology of the reference, and the other columns are the differences between the simulations and the reference (bias maps if the reference is an observational reference). It is based on the mechanism of the Atlas Explorer.

Here is the description of the atmosphere atlases.

***Atlas name on frontpage: [Atmosphere Surface - seasonal](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/Atmosphere_Surface/atlas_Atmosphere_Surface_standard_comparison.html)***

- Atlas directory: **Atmosphere_Surface**
- **bias maps against a reference (first column: climatology of the reference)**:
  - activated by the instruction **_do_atmos_maps = True_**
  - for Global, annual mean, DJF and JJA
  - surface variables:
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
- additional instructions in the parameter file:
  * my_seasons: python list with the seasons
  * atmos_variables_list: python list of variables
  * atmos_variables: final python list used by the atlas; the loop creates dictionaries with one variable, one season from my_season, and adds additionnal project-dependant specifications to access the datasets

***Atlas name on frontpage: [NH Polar St. Atmosphere Surface](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/NH_Polar_Atmosphere_Surface/atlas_NH_Polar_Atmosphere_Surface_standard_comparison.html)*** and ***[SH Polar St. Atmosphere Surface](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/SH_Polar_Atmosphere_Surface/atlas_SH_Polar_Atmosphere_Surface_standard_comparison.html)***
- Atlas directories: **NH_Polar_Atmosphere_Surface** and **SH_Polar_Atmosphere_Surface**
- Northern Hemisphere Polar Stereographic projection, annual mean, DJF and JJA
- Instructions and variables are the same as **Atmosphere_Surface**

***Atlas name on frontpage: [Atmosphere Standard press. lev. - seasonal](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/fabric/C-ESM-EP/standard_comparison_jservon/Atmosphere_StdPressLev/atlas_Atmosphere_StdPressLev_standard_comparison.html)***
- Atlas directory: **Atmosphere_StdPressLev**
- Global Robinson projection, annual mean, DJF and JJA
- Instructions are the same as **Atmosphere_Surface**
- Variables:
  * zonal and meridional wind speed (ua, va) and temperature (ta)  on the column, at 850 and 200mb
  * Geopotential Height (zg) at 500mb

***Atlas name on frontpage: [NH Polar St. Atmosphere Standard press. lev.](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/NH_Polar_Atmosphere_StdPressLev/atlas_NH_Polar_Atmosphere_StdPressLev_standard_comparison.html)*** and ***[SH Polar St. Atmosphere Standard press. lev.](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/SH_Polar_Atmosphere_StdPressLev/atlas_SH_Polar_Atmosphere_StdPressLev_standard_comparison.html)***
- Atlas directory: **NH_Polar_Atmosphere_StdPressLev** and **SH_Polar_Atmosphere_StdPressLev**
- Northern Hemisphere Polar Stereographic projection, annual mean, DJF and JJA
- Instructions and variables are the same as **Atmosphere_StdPressLev**

***Atlas name on frontpage: [Atmosphere Zonal mean - seasonal](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/fabric/C-ESM-EP/standard_comparison_jservon/Atmosphere_zonmean/atlas_Atmosphere_zonmean_standard_comparison.html)***
- Atlas directory: **Atmosphere_zonmean**
- Zonal averages lat/pressure sections, annual mean, DJF and JJA
- Instructions are the same as **Atmosphere_Surface**
- Variables (**atmos_variables_list**):
  * zonal and meridional wind speed: ua, va
  * temperature: ta
  * specific and relative humidity: hus, hur

### Ocean: 4 atlases with the NEMO group
The NEMO atlases are the result of a working group that specified the essential diagnostics to evaluate the ocean in a coupled model.

**Atlas name on frontpage: [NEMO General Diagnostics](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/NEMO_main/atlas_NEMO_main_standard_comparison.html):**
- Atlas directory: **NEMO_main**
- **Bias maps of surface variables**:
  * activated by the instruction **_do_ocean_2D_maps=True_**
  * Global, annual mean, DJF and JJA
  * for the variables in **ocean_2D_variables**:
    * Sea Surface Temperture (SST): tos
    * Sea Surface Salinity (SSS): sos
    * Sea Surface Height (SSH): zos
    * Precipitation - Evaporation: wfo
- **Mixed Layer Depth (mlotst)**:
  * activated by the instruction **_do_MLD_maps=True_**
  * climatology of De Boyer Montegut (first column)
  * full field of the simulations (subsequent columns)
  * on annual mean, DJF, JJA and annual Max for global and polar stereographic projections
- **Wind Stress Curl (socurl)**:
  * activated by the instruction **_do_curl_maps=True_**
  * method: cdfcurl (cdftools); **only for ORCA grid**
  * full field of the simulations
  * on annual mean, DJF, JJA for global, North Atlantic and Southern ocean (polar stereographic)
- **MOC Diagnostics**:
  * activated by the instruction **_do_ATLAS_MOC_DIAGS=True_**
  * Global, Atlantique, Pacific and Indian MOC (python list **MOC_basins**)
  * lat/depth sections
  * method: uses the zomsf[basin] variables if they exist, or compute the Meridional Overturning Circulation using msft
- **Sea ice maps**:
  * activated in parameter file by **_do_seaice_maps=True_**
    * Sea ice concentration (sic) map (colors) of the simulation vs isocontour 15 of the reference (NSIDC by default)
    * sea ice thickness (sit) and sea ice volume (sic*sit), full field
- **Annual cycle of the total volume of sea ice**:
    * activated with **_do_seaice_annual_cycle=True_**
    * Northern and Southern Hemisphere separately

**Atlas name on frontpage: [NEMO T - S @depth](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/NEMO_depthlevels/atlas_NEMO_depthlevels_standard_comparison.html) :**
- Atlas directory: **NEMO_depthlevels**
- **Bias maps**:
  * switch on in parameter file with **_do_ocean_2D_maps=True_**
  * potential temperature (thetao) and salinity (so)
  * at 200m and 1000m
  * method: 'cdo intlevel' on thetao and so
  * **runs in parallel** with **do_parallel=True**


**Atlas name on frontpage: [NEMO zonal means](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/NEMO_zonmean/atlas_NEMO_zonmean_standard_comparison.html)**
- Atlas directory: **NEMO_zonmean**
- **Zonal averages of 3D potential temperature (thetao) and salinity (so) per basin**
  - instruction **_do_ATLAS_ZONALMEAN_SLICES=True_**
  - lat/depth sections of zonal averages
  - method: uses the zo[var][basin] variables when available; if not, regrid the model both horizontally and vertically on WOA13 and uses the WOA13 land-sea mask and basins masks to compute the zonal averages ('cdo zonmean' on the model regridded on the regular grid of WOA13)

**Atlas name on frontpage: [NEMO PISCES](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/NEMO_PISCES/atlas_NEMO_PISCES_standard_comparison.html):**
- Atlas directory: **NEMO_PISCES**
- **Bias maps against WOA09**:
  - instruction **_do_biogeochemistry_2D_maps=True_**
  - Variables (python list **ocebio_2D_variables**):
    - Nitrates: NO3
    - phosphate: PO4
    - Silicate: Si
    - Oxygen: O2
    - at surface (first model level), 300, 1000 and 2500m at depth
    - method: 'cdo sellevidx,1' on the 3D variables to get the first level and 'cdo intlevel,${depth}' to get the 300, 1000 and 2500m levels

### Land Surfaces: ORCHIDEE group
This atlas was born from consultations with the ORCHIDEE group.

**Atlas name on frontpage: [ORCHIDEE](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/ORCHIDEE/atlas_ORCHIDEE_standard_comparison.html)**

- Atlas directory: **ORCHIDEE**
- Three main thematics: **Water, energy and carbon budget**
- Section on **Energy Budget**:
  - variables (python list **variables_energy_budget**):
    * Latent Heat Flux: fluxlat
    * Sensible Heat Flux: fluxsens
    * Surface Albedo 'Visible': albis
    * Surface Albedo 'Near Infra Red': albnir
    * 2m air temperature: tair
    * SW down at surface: swdown
    * LW down at surface: lwdown
  - instruction **_do_ORCHIDEE_Energy_Budget_climobs_bias_modelmodeldiff_maps=True_**: section with climatologies, bias maps and model-model differences
  - instruction **_do_ORCHIDEE_Energy_Budget_climobs_bias_maps=True_**: section with climatology of the reference and bias maps
  - instruction **_do_ORCHIDEE_Energy_Budget_climrefmodel_modelmodeldiff_maps=True_**: section with climatology of first simulation and model-model differencies
- Section on **Water Budget**:
  - variables (python list **variables_water_budget**):
    * Evaporation Bare soil: evapnu
    * Sublimation: subli
    * Total evaporation: evap
    * Runoff: runoff
    * Drainage: drainage
    * Snow fall: snow
  - instruction **_do_ORCHIDEE_Water_Budget_climobs_bias_modelmodeldiff_maps=True_**: section with climatologies, bias maps and model-model differences
  - instruction **_do_ORCHIDEE_Water_Budget_climobs_bias_maps=True_**: section with climatology of the reference and bias maps
  - instruction **_do_ORCHIDEE_Water_Budget_climrefmodel_modelmodeldiff_maps=True_**: section with climatology of first simulation and model-model differencies
- Section on **Carbon Budget**:
  - variables (python list **variables_carbon_budget**):
    * Global Primary Productivity: gpptot
    * Leaf Area Index: lai
    * GPP treeFracPrimDec
    * GPP treeFracPrimEver
    * GPP c3PftFrac
    * GPP c4PftFrac
    * Total soil carbon: total_soil_carbon_PFT_tot
  - instruction **_do_ORCHIDEE_Carbon_Budget_climobs_bias_modelmodeldiff_maps=True_**: section with climatologies, bias maps and model-model differences
  - instruction **_do_ORCHIDEE_Carbon_Budget_climobs_bias_maps=True_**: section with climatology of the reference and bias maps
  - instruction **_do_ORCHIDEE_Carbon_Budget_climrefmodel_modelmodeldiff_maps=True_**: section with climatology of first simulation and model-model differencies

### ENSO CLIVAR diagnostics
**Atlas name on frontpage: [ENSO CLIVAR diagnostics](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/ENSO/atlas_ENSO_standard_comparison.html)**

This collection of diagnostics correspond to the recommandations of the CLIVAR group for the evaluation of ENSO.
- Atlas directory: **ENSO**
- one global instruction **_do_ENSO_CLIVAR=True_** to activate the whole section; additional instructions activate:
  - SSTA Nino3.4 index: monthly SST averaged over 210-270W / -5/5N, annual cycle removed => **_do_ENSO_CLIVAR_sstanino3_timeseries=True_**
  - map of the standard deviations of SSTA (monthly SST anomalies against annual cycle) => **_do_ENSO_CLIVAR_SSTA_std_maps=True_**
  - climatology of the precipitations (pr) => **_do_ENSO_CLIVAR_pr_climatology_maps=True_**
  - climatology of the zonal wind stress (tauu) => **_do_ENSO_CLIVAR_tauu_climatology_maps=True_**
  - map of regression coefficients between zonal wind stress (tauu, by grid point) and the Nino3.4 index: d(tauu)/d(SSTA Nino3.4) => **_do_ENSO_CLIVAR_linearRegression_dtauu_dsstanino3_maps=True_**
  - map of regression coefficients between Shortwave (rsut, by grid point) and the Nino3.4 index: d(rsut)/d(SSTA Nino3.4) => **_do_ENSO_CLIVAR_linearRegression_drsds_dsstanino3_maps=True_**
  - annual cycles of:
    * SST Nino3.4 (raw value)
    * SSTA Nino3.4 (anomalies)
    * Standard deviation of SSTA month by month
    * one plot with all simulations together and plots with one simulations vs reference
    * **_do_ENSO_CLIVAR_SSTA_annualcycles=True_**
  - profile of the annual mean climatology of zonal wind stress (-5/5N):
    * one plot with all simulations together and plots with one simulations vs reference
    * **_do_ENSO_CLIVAR_longitudinal_profile_tauu=True_**


### Turbulent Air-Sea Fluxes: Gainusa-Bogdan et al (2016) and Hotelling Test optional atlas:
**Atlas name on frontpage: [Turbulent Air-Sea Fluxes (GB2015)](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/TurbulentAirSeaFluxes/atlas_TurbulentAirSeaFluxes_standard_comparison.html)**

This atlas shows the maps from the paper Gainusa-Bogdan et al 2016 (see the paper for more details).
We use an ensemble or reference observational datasets as the reference.
The maps show where the model is out of the range of the observational ensemble (dots on the maps). The differences are calculated against the ensemble mean of the observational ensemble. Note that we do not consider the ensemble mean of the observational ensemble as the best estimate of the fluxes climatologies, but it gives us an indication on the sign and magnitude of the difference.
- Atlas directory: **TurbulentAirSeaFluxes**
- Variables (python list **TurbFluxes_variables**):
  * Latent and Sensible Heat Fluxes (hfls and hfss)
  * Zonal and Meridional Wind stress (tauu and tauv)
- instruction **_do_GLB_SFlux_maps=True_**: Global / annual mean (fewer observational products in the ensemble)
- instruction **_do_Tropics_SFlux_maps=True_**: Tropical band (-30/30N), annual mean and seasonal

### Large scale Metrics: parallel coordinates with PCMDI metrics package
**Atlas name on frontpage: [Parallel Coordinates - PMP PCMDI](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/ParallelCoordinates_Atmosphere/ParallelCoordinates_Atmosphere_standard_comparison.html)**
- Atlas directory: **ParallelCoordinates_Atmosphere**

We use the PMP (PCMDI Metrics Package) to compute a set of evaluation/performance metrics.
The page shows the results using the plotting method called parallel coordinates: the vertical axes display the results of the metrics of the models in raw values and the range of values covered by the axes corresponds to the range of values covered by the available results. The models are identified by lines connecting the scores obtained by each model on each metric.
The CMIP5 ensemble (grey lines) gives us a background for a range of values.
The columns are sorted so that the reference simulation appears as an ascending line from the left to the right to ease the visualization of the results. It helps highlighting whether the simulations are 'better' or 'worse' on the metrics against the 'model version to beat'.
Syntax:
- rms: Root Mean Square Error
- rms: Centered (de-biased) Root Mean Square Error
- bias: explicit
- cor: spatial (pattern) correlation
- xyt: spatio temporal (the 12 maps of the climatological months)
- xy: spatial only (the metric is computed on a map)
- ann: annual mean if associated with xy, the annual cycle if associated with xyt 
- djf, mam, jja, son: the season of the map (there is no xyt for the seasons)
- GLB, NHEX, TROPICS, SHEX: the geographical domain: global, Extratropical Northern Hemisphere (20/90N), Tropical band (-20/20N), Extratropical Southern Hemisphere (20/90S)
- variables:
  * atmosphere only -> tas, pr, prw, psl, rltcre, rstcre, [ua,va,ta][850,200], zg500
  * depending on the availability of the data (missing variables listed under the legend)

The first section shows metrics on the annual cycle (rms_xyt) and the annual mean map (rmsc_xy, bias_xy and cor_xy) over the globe. These are the results that are mostly used as first check for model evaluation of the mean state.
The second section consists in seasonal/regional metrics to go in further details.
The user can control the content of those sections using the **metrics_sections** python list. Each element of this list is a dictionary describing for the section:
- the statistics
- the region
- season
- and the title of the section 

### Tuning Metrics: metrics on SST 50°S/50°N

Metrics used for the tuning of the IPSL-CM6 model:
- raw value of the SST averaged over the 50°S/50°N area (mean state / bias)
- Root Mean Square (RMS) and de-biased RMS (RMSC) on the annual mean map
- results shown additionnally for all available CMIP5 models


### Atlas Explorer
**Atlas name on frontpage:  [Atlas Explorer](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/AtlasExplorer/atlas_AtlasExplorer_standard_comparison.html)**

- atlas directory: **AtlasExplorer**

The scientific content of [Atlas Explorer](https://github.com/jservonnat/C-ESM-EP/wiki/Using-Atlas-Explorer) consists of the climatology of a reference and difference maps with this reference. **The variables, seasons, projections... are up to you!**

### Optional atlases:
- Hotelling Test
- Atlantic Atmosphere Surface
- Focus Atlantic AMOC Surface
- Precip Annual Cycle
- Tuning Metrics
- Check data request ping