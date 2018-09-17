(in progress)

This page documents the content and organization of the C-ESM-EP code.

This is what you get when you clone the C-ESM-EP (following 'The C-ESM-EP in a nutshell'):
(**path_to_your_cesmep_workdir** is where you cloned the C-ESM-EP)

${path_to_your_cesmep_workdir}/C-ESM-EP/
   - run_C-ESM-EP.py

     _The job launcher of the C-ESM-EP. No need to edit (only for advanced users/developers)_
   - main_C-ESM-EP.py
   - lite_main_C-ESM-EP.py
   - PMP_C-ESM-EP.py
   - setenv_C-ESM-EP.sh
   - locations.py
   - standard_comparison/
     - datasets_setup.py
     - job_C-ESM-EP.sh
     - job_PMP_C-ESM-EP.sh
     - and the standard atlas directories (see here the details on those atlas directories)
   - set_available_period_ts_clim.py
   - cesmep_simu_finder.py
   - custom_plot_params.py
   - clean_out_error.sh
   - share/
     - cesmep_modules/ (branch new_structure_1.1)
       - CM_atlas/
         - time_manager.py
         - colors_manager.py
         - plot_CM_atlas.py
         - parallel_CM_atlas.py
         - plot_ENSO_atlas.py
         - plot_WaterBudget_IPSL.py
         - ORCHIDEE_function.py
         - __init__.py
       - LMDZ_SE_atlas/
         - atlas_LMDZ_SE.py
         - plot_LMDZ_SE_atlas.py
         - lmdz_SE.py
         - __init__.py
       - NEMO_atlas_v2/
         - plot_NEMO_CERFACS.py
         - SurfaceFluxes_GB2015.py
         - plot_NEMO_atlas.py
         - __init__.py
       - PMP_MG/
         - MetricsGardenv2.py
         - PMP_MG_time_manager.py
         - __init__.py
       - reference/
         - reference.py
         - __init__.py
     - default/
         - default_atlas_settings.py
     - fp_template/
         - cesmep_atlas_style_css
         - C-ESM-EP_template.html
         - edit_error_html.py
         - Running_template.html
         - CESMEP_bandeau.png
         - copy_html_error_page.sh
         - error_template.html
     - optional_atlas/
         - see details here
     - scientific_packages/
         - Hotelling_Test/
         - parallel_coordinates/
         - TuningMetrics/
         - UEVE_otorres/
         - WaterBudgetSketch
   - Documentation
   - README.md
 