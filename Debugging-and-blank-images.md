If an atlas failed, you have different options.

First, check the value of the variable **safe_mode** in the associated parameter file (in comparison/component).
- safe_mode = True means that the C-ESM-EP will keep going if it encounters an error, and return a blank image for the associated plot
- safe_mode = False means that the C-ESM-EP will stop when there is an error

As well, be sure that you set
```
clog('debug')
```
to maximize the volume of informations provided by the C-ESM-EP.

Then, you have two methods to track down the error:
- in the .e (error) and .o (output) files in the associated directory comparison/component (with the params_[...].py file) if you submitted the jobs using run_C-ESM-EP.py
- or by running the atlas interactively (only on Ciclad!! see below).

In both cases, the most common error comes from a bad dataset specification in datasets_setup (No File Found error).
**[Check this page for more details](https://github.com/jservonnat/C-ESM-EP/wiki/Debug-the-No-File-Found-error)**

## Running the C-ESM-EP interactively (only on Ciclad)
Running the C-ESM-EP interactively can be more convenient to get the error more quickly.
First, submit an interactive session like this:
```
qsub -IV -q std -l mem=10gb -l vmem=12gb
```
(set the memory according to your needs)

Then, go back to your comparison directory:
```
cd C-ESM-EP/my_comparison
```
You can then run your component interactively like this:
```
./job_C-ESM-EP.sh my_component
```
with my_component being the name of the component you are interested (could be AtlasExplorer, Atmosphere_Surface, NEMO_main, ORCHIDEE...)

The execution of the C-ESM-EP will stop at the error, that you will have to understand to solve it.
If you don't understand it, send an e-mail to cesmep-users@lsce.ipsl.fr or **[post an issue](https://github.com/jservonnat/C-ESM-EP/issues)** with the error message (at the end of the .e file or the end of the interactive execution) and **the path to your .e and .o files**. 

**Note**: the shell can have display issues when working on a submitted interactive session. If you want to edit a file (do a correction after finding an error for instance) it's more convenient to work on another shell in parallel.