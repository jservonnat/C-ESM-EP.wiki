The C-ESM-EP is a way to apply collections of diagnostics to a set of simulations.

It is intimately linked with the concept of **comparison**.

In the C-ESM-EP vocabulary, **a comparison is a directory** containing:
- **subdirectories for the atlases** (collections of diagnostics); each one contains a parameter file that controls the execution of the diagnostics in main_C-ESM-EP.py
- a python file **datasets_setup.py**: this is where the user specifies the datasets that will be taken as inputs of the C-ESM-EP

### Foreword: keep only the atlases you need for your comparison
It is advised to keep in your comparison directory only the atlases subdirectories you need.
The C-ESM-EP runs only the atlases available in the comparison directory. As well, the C-ESM-EP frontpage contains only the links to the atlases available for the comparison.
Do not hesitate to remove the subdirectories you don't need to avoid unnecessary computation and storage of the results.
The atlases subdirectories (with the parameter files) are available in standard_comparison (or a 'git pull' away) and share/optional_atlas if you need them.

### Adding my datasets to datasets_setup.py
In datasets_setup.py, there is a python list 'models' which elements are python dictionaries describing the access to the datasets. They are basically the set of keywords/values that are provided to the CliMAF ds() function to access the data, without the keyword 'variable'. We will see now how to add your own datasets.

In CLiMAF, the different data structures are described with **CliMAF 'projects'**. Each CliMAF project provides access to the datasets through keywords/values:
```
- simulation
- frequency
- period
```
and other keywords that are specific to the projects.

The most commonly used projects are **'CMIP5'** (CMIP5 archive on Ciclad) and **'IGCM_OUT'** (data tree produced by libIGCM = most of the model outputs produced at IPSL).

Here is an example of a CMIP5 dataset definition and an IPSLCM6 coupled model simulation in datasets_setup.py:
```
models = [
   dict(
	project = 'CMIP5',
	model = 'IPSL-CM5A-LR',
	experiment = 'historical',
	simulation = 'r1i1p1',
	frequency = 'monthly',
	period = '1980-2005'
       ),
   dict(project = 'IGCM_OUT',
        root = '/ccc/store/cont003/thredds',
        login = 'p86caub',
        model = 'IPSLCM6',
        simulation = 'CM605-LR-pdCtrl01',
        frequency = ’monthly',
        clim_period = ‘last_20Y'
       )
]

```
### Using the common_keys
In datasets_setup.py, you will see a mechanism to specify common keys for the elements of models. This to avoid duplicating the keywords in the dictionaries of models that are the same among a set of datasets.
The mechanism in standard_comparison/datasets_setup.py adds the key/values to the IGCM_OUT dataset dictionaries that are not already specified in models.

### ts_period and clim_period
