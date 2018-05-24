(in progress)

Atlas Explorer is a working space of the C-ESM-EP. In other words, it is not a pre-defined, community validated set of specific scientific diagnostics.
It is a way to create html pages with lines of plots:
- first plot (on the left) is the climatology of the reference
- subsequent plots are the difference maps of the datasets specified in datasets_setup.py with the reference
Each line is a variable (potentially with custom analysis or plot specifications).

Note: most of the bias maps in the C-ESM-EP (Atmosphere_Surface, NEMO_main, PISCES, ORCHIDEE...) are generated using the Atlas Explorer mechanism. This page can be very helpful if you want to customize those atlases.


General specifications in AtlasExplorer/params_AtlasExplorer.py

The first block of instructions in params_AtlasExplorer.py is the same in all the C-ESM-EP parameter files.
```
verbose='debug'
```
The variable verbose controls the verbosity of CliMAF. This controls the amount of informations output by CliMAF in the .e files (or during an interactive execution).
'debug' is the most verby mode, and 'critical' is the minimum.
(we advise to leave it to 'debug')
```
# -- Safe Mode (set to False and verbose='debug' if you want to debug)
safe_mode = True
```
The safe_mode is a mechanism that allows the execution of the atlas to go on even if you encounter an error on a given plot on the way. It will return a blank image if the C-ESM-EP was not able to do the plot (file not available, problem with the plot...). Set it to False if you want to force the atlas to stop and return the error message on a given failed plot to debug.
```
# -- Set to 'True' (string) to clean the CliMAF cache
clean_cache = 'False'
```
Set it to 'True' (string, not boolean!) to clean the cache (it will execute a craz() CliMAF command and totally clean the cache).

```
# -- Patterns to clean the cache at the end of the execution of the atlas
routine_cache_cleaning = [dict(age='+20')]
```
This is an important functionality: it cleans the cache at the end of the execution of the atlas by making a loop on the dictionaries of the list routine_cache_cleaning to provide those lists of arguments to CliMAF crm()


Variable-dependant specifications in AtlasExplorer/params_AtlasExplorer.py