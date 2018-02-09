The C-ESM-EP is a way to apply collections of diagnostics to a set of simulations.

It is intimately linked with the concept of **comparison**.

In the C-ESM-EP vocabulary, **a comparison is a directory** containing:
- **subdirectories for the atlases** (collections of diagnostics); each one contains a parameter file that controls the execution of the diagnostics in main_C-ESM-EP.py
- a python file **datasets_setup.py**: this is where the user specifies the datasets that will be taken as inputs of the C-ESM-EP

### Keep only the atlases you need for your comparison
It is advised to keep in your comparison directory only the atlases subdirectories you need.
The C-ESM-EP runs only the atlases available in the comparison directory. As well, the C-ESM-EP frontpage contains only the links to the atlases available for the comparison.
Do not hesitate to remove the subdirectories you don't need to avoid unnecessary computation and storage of the results.
The atlases subdirectories (with the parameter files) are available in standard_comparison (or a 'git pull' away) and share/optional_atlas if you need them.

### Adding my datasets to datasets_setup.py

