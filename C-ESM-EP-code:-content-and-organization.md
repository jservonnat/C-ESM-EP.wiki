(in progress)

This page documents the content and organization of the C-ESM-EP code.

This is what you get when you clone the C-ESM-EP (following 'The C-ESM-EP in a nutshell'):
(**path_to_your_cesmep_workdir** is where you cloned the C-ESM-EP)

${path_to_your_cesmep_workdir}/C-ESM-EP/
   - **run_C-ESM-EP.py**

     _The job launcher of the C-ESM-EP. No need to edit (only for advanced users/developers)_
   - **main_C-ESM-EP.py**

     _The core script of the C-ESM-EP. This is where we run the diagnostics and build the html page of each atlas. If you want to see how to add your own diagnostic, [check this page](https://github.com/jservonnat/C-ESM-EP/wiki/Add-your-own-diagnostic-to-the-C-ESM-EP)._
   - **lite_main_C-ESM-EP.py**

     _This is a lite version of main_C-ESM-EP.py for a lighter development framework for new developers. It has not been really tested yet._
   - **PMP_C-ESM-EP.py**

     _The equivalent of main_C-ESM-EP.py to run the PMP (PCMDI Metrics Package) and do the plots._
   - **setenv_C-ESM-EP.sh**

     _Source this script to setup your environment properly to use the C-ESM-EP (automatically sourced before submission of a cesmep job)._
   - **locations.py**

     _This is where you set up the paths to the output directories for the atlases, the url of the web servers, depending on where you work._
   - **standard_comparison/**
     _standard_comparison is a typical example of a comparison of simulations/models that we do with the C-ESM-EP. It also serves as testing when you install the C-ESM-EP for the first time. [See here how to run it](https://github.com/jservonnat/C-ESM-EP/wiki/The-C-ESM-EP-in-a-nutshell)._
     - **datasets_setup.py**
       _Specify the datasets (simulations/models) you want to compare in this file (details [here](https://github.com/jservonnat/C-ESM-EP/wiki/Building-my-comparison-part-1:-datasets_setup.py-and-atlas-subdirectories) and even more details [here](https://github.com/jservonnat/C-ESM-EP/wiki/Building-my-comparison-part-2:-more-on-datasets_setup.py))_
     - **job_C-ESM-EP.sh**
       _Job script used by run_C-ESM-EP.py to submit the C-ESM-EP jobs (one per atlas)_
     - **job_PMP_C-ESM-EP.sh**
       _Same for the PMP jobs_
     - **and the standard atlas directories ([see here the details on those atlas directories](https://github.com/jservonnat/C-ESM-EP/wiki/Scientific-content-of-the-C-ESM-EP))
   - **set_available_period_ts_clim.py**
   - **cesmep_simu_finder.py**
   - **custom_plot_params.py**
   - **clean_out_error.sh**
   - **share/**
     - **cesmep_modules/** (branch new_structure_1.1)
       - **CM_atlas/**
         - **time_manager.py**
         - **colors_manager.py**
         - **plot_CM_atlas.py**
         - **parallel_CM_atlas.py**
         - **plot_ENSO_atlas.py**
         - **plot_WaterBudget_IPSL.py**
         - **ORCHIDEE_function.py**
         - **__init__.py**
       - **LMDZ_SE_atlas/**
         - **atlas_LMDZ_SE.py**
         - **plot_LMDZ_SE_atlas.py**
         - **lmdz_SE.py**
         - **__init__.py**
       - **NEMO_atlas_v2/**
         - **plot_NEMO_CERFACS.py**
         - **SurfaceFluxes_GB2015.py**
         - **plot_NEMO_atlas.py**
         - **__init__.py**
       - **PMP_MG/**
         - **MetricsGardenv2.py**
         - **PMP_MG_time_manager.py**
         - **__init__.py**
       - **reference/**
         - **reference.py**
         - **__init__.py**
     - **default/**
         - **default_atlas_settings.py**
     - **fp_template/**
         - **cesmep_atlas_style_css**
         - **C-ESM-EP_template.html**
         - **edit_error_html.py**
         - **Running_template.html**
         - **CESMEP_bandeau.png**
         - **copy_html_error_page.sh**
         - **error_template.html**
     - **optional_atlas/**
         - **see details here**
     - **scientific_packages/**
         - **Hotelling_Test/**
         - **parallel_coordinates/**
         - **TuningMetrics/**
         - **UEVE_otorres/**
         - **WaterBudgetSketch**
   - **Documentation**
   - **README.md**
 