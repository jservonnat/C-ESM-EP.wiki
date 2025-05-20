# Welcome to the C-ESM-EP wiki!
![](https://github.com/jservonnat/C-ESM-EP/blob/master/share/fp_template/CESMEP_bandeau.png)

-----
**NEWS**

**The news are now available at [the news page](news)**

**You can run C-ESM-EP on a libIGCM simulation**, either during the run post-processing or afterwards; this works at TGCC, IDRIS and spirit; see [Running the C-ESM-EP with libIGCM](Using-C%E2%80%90ESM%E2%80%90EP-with-libIGCM)

-----
## C-ESM-EP 4 CMIP7: the 2025 spring coding party
- Get started with the page **[The C-ESM-EP in a nutshell](https://github.com/jservonnat/C-ESM-EP/wiki/The-C-ESM-EP-in-a-nutshell)**.
- [How to contribute on GitHub with new diagnostics and more for the C-ESM-EP](https://github.com/jservonnat/C-ESM-EP/wiki/How-to-contribute-to-the-C%E2%80%90ESM%E2%80%90EP-code-(for-the-CMC-group))
- [I want to use the C-ESM-EP on my own datasets, how can I do it?](https://github.com/jservonnat/C-ESM-EP/wiki/Add-your-own-datasets-to-the-C-ESM-EP:-simulations-or-references)
- [How to add new variables to an existing atlas? Change the reference? Specify multiple references?](https://github.com/jservonnat/C-ESM-EP/wiki/Adding-new-variables-to-an-existing-atlas,-change-the-reference,-specify-multiple-references-(based-on-Atlas-Explorer))
- [Adding my own diagnostic / script to the C-ESM-EP](https://github.com/jservonnat/C-ESM-EP/wiki/Add-your-own-diagnostic-to-the-C-ESM-EP)

And if you didn't find the answers you need:
- scroll down the page to see if it's there
- send your question to Jerome by e-mail with **[C-ESM-EP 4 CMIP7]** in the title
-----

The **C-ESM-EP consists of a set of predefined – community validated (IPSL-CNRM-CERFACS) set of evaluation diagnostics by component/thematic** ([follow this link to see the standard comparison as example](https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/jservon/C-ESM-EP/standard_comparison_jservon/C-ESM-EP_standard_comparison.html)) that can be run typically on a set of climate model simulations during the development phase of an ESM. It provides an efficient way to systematically compare results of different simulations while benefiting from the mechanisms of Atlas Explorer to finess the analysis (choosing the periods for a set of diagnostics, controlling the plot parameters…). The result is a front html page with links to the html pages of the atlases of the different components/thematics.

Atlas Explorer is an easy and flexible way to produce an html page showing climatologies and difference maps (with a reference) on a set of datasets (simulations, models, different periods…). The main goal of the Atlas Explorer is to provide the user with a set of predefined features to assess a variable (plotting parameters, default observational reference) while keeping a lot of control on the diagnostics from only one parameter file.

-----

### Scientific content of the C-ESM-EP
[All you need to know about the scientific content (available atlases/diagnostics) of the C-ESM-EP: follow this link.](https://github.com/jservonnat/C-ESM-EP/wiki/Scientific-content-of-the-C-ESM-EP)

### Structure and content of the code of the C-ESM-EP
[Everything you need to know is here.](https://github.com/jservonnat/C-ESM-EP/wiki/NEW-C-ESM-EP-v2-code:-content-and-organization).

-----
You will find here everything you need to know to run the C-ESM-EP.
And don't forget to **[subscribe to cesmep-users at lists.lsce.ipsl.fr ](https://lists.lsce.ipsl.fr/sympa/info/cesmep-users)**!

### How to use the C-ESM-EP
**Follow the steps below to fully enjoy using the C-ESM-EP!**

- Do not miss the **FAQ** at the bottom of the page

- Have a look at **[the requirements](https://github.com/jservonnat/C-ESM-EP/wiki/Requirements-to-use-the-C-ESM-EP)** to set yourself properly.

- Get started with the page **[The C-ESM-EP in a nutshell](https://github.com/jservonnat/C-ESM-EP/wiki/The-C-ESM-EP-in-a-nutshell)**. If running at CNRM, [[ some specific directives | Specifics-for-using-C-ESM-EP-at-CNRM ]] do apply.

- You can carry on with **[Building my comparison part 1](https://github.com/jservonnat/C-ESM-EP/wiki/Building-my-comparison-part-1:-datasets_setup.py-and-atlas-subdirectories)** and **[part 2](https://github.com/jservonnat/C-ESM-EP/wiki/Building-my-comparison-part-2:-more-on-datasets_setup.py)** ; In **[part 1](https://github.com/jservonnat/C-ESM-EP/wiki/Building-my-comparison-part-1:-datasets_setup.py-and-atlas-subdirectories)** you will find:
  - [**1. Adding my datasets to datasets_setup.py**](https://github.com/jservonnat/C-ESM-EP/wiki/Building-my-comparison-part-1:-datasets_setup.py-and-atlas-subdirectories#1-adding-my-datasets-to-datasets_setuppy)
  - [**2. Using the common_keys**](https://github.com/jservonnat/C-ESM-EP/wiki/Building-my-comparison-part-1:-datasets_setup.py-and-atlas-subdirectories#2-using-the-common_keys)
  - [**3. ts_period, clim_period and the period manager**](https://github.com/jservonnat/C-ESM-EP/wiki/Building-my-comparison-part-1:-datasets_setup.py-and-atlas-subdirectories#3-ts_period-clim_period-and-the-period-manager)
  - [**4. The customname: control the name in the plot**](https://github.com/jservonnat/C-ESM-EP/wiki/Building-my-comparison-part-1:-datasets_setup.py-and-atlas-subdirectories#4-the-customname-control-the-name-in-the-plot)
  - [**5. Control the reference used to compute the differences**](https://github.com/jservonnat/C-ESM-EP/wiki/Building-my-comparison-part-1:-datasets_setup.py-and-atlas-subdirectories#5-control-the-reference-used-to-compute-the-differences)
  - [**6. One word on colors to identify your datasets in the C-ESM-EP**](https://github.com/jservonnat/C-ESM-EP/wiki/Building-my-comparison-part-1:-datasets_setup.py-and-atlas-subdirectories#6-one-word-on-colors-to-identify-your-datasets-in-the-c-esm-ep)


- **[See here](https://github.com/jservonnat/C-ESM-EP/wiki/Add-your-own-datasets-to-the-C-ESM-EP:-simulations-or-references)** how to add your files (your own data trees, results, that are stored in your directories)

- Next, have a look at how to use **[set_available_period_ts_clim.py](https://github.com/jservonnat/C-ESM-EP/wiki/Find-ts_period-and-clim_period-once-(and-discard-period-manager-afterwards))** to take advantage of a faster C-ESM-EP.

- See how you can customize the bias maps in your atlas using **[the Atlas Explorer mechanism](https://github.com/jservonnat/C-ESM-EP/wiki/Using-Atlas-Explorer)** that provides a great number of possibilities!

- **[You want to add new variables to your atlas](https://github.com/jservonnat/C-ESM-EP/wiki/Adding-new-variables-to-an-existing-atlas-(based-on-Atlas-Explorer))?**

- And in case that was not enough to fit your needs, you can always **[add your own diagnostic/script to the C-ESM-EP](https://github.com/jservonnat/C-ESM-EP/wiki/Add-your-own-diagnostic-to-the-C-ESM-EP_v2)** (see [here for C-ESM-EP_v1](https://github.com/jservonnat/C-ESM-EP/wiki/Add-your-own-diagnostic-to-the-C-ESM-EP_v1))

- **Really important!!** In case of a highly unprobable **error** (yes, it can happen :) ) or **blank images** that you do not expect to be missing, go to **[this page](https://github.com/jservonnat/C-ESM-EP/wiki/Debugging-and-blank-images)**.

- Eventually, in case of an error that you can't fix with those pages, you can send an e-mail to jerome . servonnat at lsce . ipsl . fr or **[write an issue on the C-ESM-EP github page](https://github.com/jservonnat/C-ESM-EP/issues)**. If you reach this point, do not hesitate to report your errors there to contribute to the documentation of the most common errors!

**FAQ**:
- [I want to use the C-ESM-EP on my own datasets, how can I do it?](https://github.com/jservonnat/C-ESM-EP/wiki/Add-your-own-datasets-to-the-C-ESM-EP:-simulations-or-references)
- [How to add new variables to an existing atlas?](https://github.com/jservonnat/C-ESM-EP/wiki/Adding-new-variables-to-an-existing-atlas-(based-on-Atlas-Explorer))
- [How to add my own diagnostic?](https://github.com/jservonnat/C-ESM-EP/wiki/Add-your-own-diagnostic-to-the-C-ESM-EP)

