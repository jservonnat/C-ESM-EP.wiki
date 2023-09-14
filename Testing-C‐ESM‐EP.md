The principle of testing a C-ESM-EP version is to run the copy of a reference comparison and to compare its outputs with the reference results of that reference comparison.

The reference comparison, named `reference_comparison` and its reference results are managed as a git repository ..... It is designed for data available on spirit machines on the ESPRI cluster

The outputs undergoing comparison are the comparison-level html files for the atlas, which themselves refer to the individual graphic files (.png). 

The PNG files are compared using ImageMagick with command `compare -compose src -metric AE`. Because the PNG files also include (as a metadata) the CliMAF Reference Syntax expression (CRS) which unambiguously define the content of the graphic, the CRS are also compared when the graphics show a difference.

A test script `check_ref_comparison.sh` is available in directory `tests/` of the C-ESM-EP code, and executes the following : 

- create a test comparison which is the copy of the reference comparison
- launch the test comparison (configured for sending a mail upon success or failure)
- launch a check job, which starts on termination of the test comparison job, and is configured for sending a mail; a normal termination of the job means a success of the comparison. 

The check job executes script `tests/compare_results.sh`; for every component with a difference in some graphs, it generates an hmtl file showing both version for each such graph, and, if their CRS are not the same, both CRS. The location for such html files is a subdirectory `diff` of the test comparison's output directory, and it is indicated in check job's output (see example further below). This script heavily relies on CliMAF module tests/tools_for_tests.py.


Executing the whole test implies this series of commands :

    # Setup the environment for C-ESM-EP
    module purge
    module use --append /net/nfs/tools/Users/SU/modulefiles/jservon
    module load climaf/env20230611_climafV3.0

    # Choose a local version of CEMSEP
    export CESMEP=/home/ssenesi/cesmep

    # Provide a cache location. It will be erased before running the test comparison
    export CESMEP_CLIMAF_CACHE=/scratchu/ssenesi/cesmep_climaf_caches/check

    # For dev purpose, you may which to use another version of CliMAF
    # export CLIMAF=~/climaf_installs/climaf_running

    # Parameter setx=1 allows to have a detailed output (by set -x)
    export setx=0

    # Where are the reference results. A relative path will refer to dir $CESMEP
    ref_results=reference_results

    $CESMEP/tests/check_ref_comparison.sh reference_comparison $ref_results user@ipsl.fr


The script output indicates useful locations :

    Check of C-ESM-EP run for comparison 'reference_comparison' was launched as comparison 'test_comparison' in
       /home/ssenesi/cesmep/test_comparison
    Its outputs will be compared with reference results in 
       /home/ssenesi/cesmep/tests/reference_results
    Test success will appear as exit status of job 'Check_C-ESM-EP_ref_comparison' (jobid = 473578), both through:
      - a mail to user@ipsl.fr 
      - and in file /home/ssenesi/cesmep/tests/Check_C-ESM-EP_reference_comparison-473578.out

Here is an example of output's verfication:

    Comparing outputs for components :
    AtlasExplorer
    4 pictures are different. See html diff file https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/ssenesi/C-ESM-EP/test_comparison_ssenesi/AtlasExplorer/diffs/atlas_AtlasExplorer_test_comparison.html
    Atmosphere_zonmean
    53 pictures are different. See html diff file https://thredds-su.ipsl.fr/thredds/fileServer/ipsl_thredds/ssenesi/C-ESM-EP/test_comparison_ssenesi/Atmosphere_zonmean/diffs/atlas_Atmosphere_zonmean_test_comparison.html


When saving new results as the new version of reference results, you should:
- record the C-ESM-EP version used (by its commit number)
- ensure that the environment used for generating the results is the default one for that C-ESM-EP version (i.e. that it wa not changed with respect to the content of the `setenv_C-ESM-EP.sh` file).