The principle of testing a C-ESM-EP version is to run the copy of a reference comparison and to compare its outputs with the reference results of that reference comparison.

The reference comparison, named `reference_comparison`, is included with C-ESM-EP code. Its reference results are managed in a dedicated GitHub repository 

The compared outputs are the top-level html files for the atlas, which refer to the comparison-level html files, which themselves refer to the individual graphic files (.png). 

The PNG files are compared using ImageMagick with command `compare -compose src -metric AE`. Because the PNG files also include (as a metadata) the CliMAF Reference Syntax expression (CRS) which unambiguously define the content of the graphic, the CRS are also compared when the graphics show a difference.

A test script is available in directory `tests/` of the C-ESM-EP code, which executes the following : 

- create a test comparison which is the copy of the reference comparison
- launch the test comparison (configured for sending a mail upon success or failure)
- launch a job, dependant on the termination of the test comparison job, configured for sending a mail 