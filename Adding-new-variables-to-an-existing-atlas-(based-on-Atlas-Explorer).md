(in progress)

**[Atlas Explorer](https://github.com/jservonnat/C-ESM-EP/wiki/Using-Atlas-Explorer)** allows controlling the variables that you want in your atlas.
This is also true for all the atlases based on the Atlas Explorer mechanism.

To add a new variable to an existing atlas, you need to:
- add it to the list of variables
- add an alias for this variable for the different projects your are interested in (if needed, [see this page](https://github.com/jservonnat/C-ESM-EP/wiki/Add-your-own-datasets-to-the-C-ESM-EP:-simulations-or-references))
- specify a reference (potentially add [a data access to your own reference files)
](https://github.com/jservonnat/C-ESM-EP/wiki/Add-your-own-datasets-to-the-C-ESM-EP:-simulations-or-references)
- create a derived variable (combination of existing variables)
- add plot parameters, either in custom_plot_params or with the dictionary of the variable

**In the following we use the Atlas Explorer parameter file as an example but it works the same way with the other atlases based on the Atlas Explorer mechanism (Atmosphere_Surface, the section controlled by do_ocean_2D_maps in NEMO_main...)**

## 1. Add your variable to the list

The list of variables of the atlas is the python list that comes with the instruction that controls the execution of the section. In this example, the instruction is **do_atlas_explorer** and the list is **atlas_explorer_variables**:
```
do_atlas_explorer        = True    # -> use atlas_explorer_variables to set your own selection of variables
atlas_explorer_variables = ['tas', 'tos',
                            dict(variable='ua', season='DJF') ]
```
Let's say that we want to add a new variable called **myvar** to the atlas. The first thing I need to do is to add **myvar** to the list:

```
atlas_explorer_variables = ['tas', 'tos',
                            dict(variable='ua', season='DJF'),
                            'myvar',
                           ]
```

## 2. Add an alias for this variable
**I now need to ensure access to myvar for the different projects I'm interested in.**
As an example, let's say that **myvar is actually the SST**. In my atlas I want to use IGCM_OUT datasets and CMIP5 datasets.
We now have different cases:
- If the variable name 'myvar' is explicitly contained in the path/filename pattern of my target files (for instance, tas, pr, ua are variable names that appear in the path/filename patterns of the CMIP5 and CMIP6 files, and the IGCM_OUT Analyse/TS_MO), I don't need to do anything.
- If the variable name 'myvar' is **not** explicitly contained in the path/filename pattern of my target files because the files contain multiple variables (for instance, in the *histmth.nc or *grid_T.nc files in the IGCM_OUT project), I need to add an alias using **filenameVar:
```
calias('IGCM_OUT', 'myvar', filenameVar='grid_T')
```
- If 'myvar' actually points to another variable name in the files (here **tos**), I also need to add an alias:
```
calias('IGCM_OUT', 'myvar', 'tos', filenameVar='grid_T')
calias('CMIP5', 'myvar', 'tos')
```
You can read this calias instruction (the first one) as: for the IGCM_OUT project, if you want to get the myvar variable, get the tos variable in the files; if you didn't find a path/filename containing tos, try to find a file containing grid_T **in place of the variable name** (check the [CliMAF documentation on calias](https://climaf.readthedocs.io/en/latest/functions_data.html?highlight=calias) for more details on calias, and/or have a look at $CLIMAF/climaf/projects/igcm_out.py).
If you want 

But if myvar is not contained 
So, if I want to access **myvar** with those projects, 