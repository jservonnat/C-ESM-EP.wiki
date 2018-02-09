### More on the IGCM_OUT project
When you use the IGCM_OUT project, CliMAF search for your file(s) by filling those patterns:
```
# -- Typically for Analyse/TS datasets, or Output
${root}/${login}[/IGCM_OUT]/${model}/${status}/${experiment}/${simulation}/${DIR}/${OUT}/${ave_length}/${simulation}_YYYYMMDD_YYYYMMDD_${frequency}_${variable}.nc

# -- And here for Analyse/SE
${root}/${login}[/IGCM_OUT]/${model}/${status}/${experiment}/${simulation}/${DIR}/${OUT}/${frequency}${clim_period_length}/
${simulation}_${frequency}_${clim_period}_1M_${variable}.nc
```

Here you can find the default values of the possible keys for the IGCM_OUT project:
```
  - root = '/path_to_store_thredds' # path (without the login) to the top of the IGCM_OUT tree
  - login = '*' # login of the producer of the simulation
  - model = '*' # explicit
  - experiment = '*' # piControl, historical, amip...
  - status = '*' # DEVT, PROD, TEST, => the SpaceName
  - simulation = '*' # name of the numerical simulation (JobName in the IGCM syntax)
  - DIR = '*' # ATM, OCE, SRF...
  - OUT = 'Analyse' # or 'Output'
  - frequency = 'monthly' # daily, annual_cycle (equivalent to 'seasonal')
  - ave_length = 'MO' # MO, DA (optionnal, but can reduce the
		      # duration of the localization by ds() )
  - period = 'fx' # explicit
  - clim_period = '????_????' # explicit
  - clim_period_length = '' # can be set to '_50Y' or '_100Y' to access
			    # the annual cycles averaged over 50yr long
			    # or 100yr long periods
```
Note: by default, CliMAF (and the C-ESM-EP) will work on **Analyse** files. If you want to work on **Output** files, set OUT='Output' in your dictionary.
Note bis: if you do so, do not work on long periods on Ciclad to avoid perturbations. If you want to regularly work on the Output files, it will be better to work on Curie directly.

### More on CMIP5
The pattern used by CliMAF to access the CMIP5 data is this one:
```
/prodigfs/project/CMIP5/output/*/${model}/${experiment}/${frequency}/${realm}/${table}/${simulation}/${version}/${variable}/${variable}_${table}_${model}_${experiment}_${simulation}_${period}.nc
```
