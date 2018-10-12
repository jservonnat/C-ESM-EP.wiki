See [[ C-ESM-EP doc home page | https://github.com/jservonnat/C-ESM-EP/wiki#welcome-to-the-c-esm-ep-wiki]] first.


As of August, 21, 2018, C-ESM-EP runs at CNRM, out of the box, as described in [[The-C-ESM-EP-in-a-nutshell]], with few specifics :
1. You should install branch **adapt_to_CNRM** by 
    * `cd /cnrm/<my_team>/USERS/<my_account>/<some subdir>` 
    * `git clone -b adapt_to_CNRM https://github.com/jservonnat/C-ESM-EP.git`
1. It uses cluster **aneto** behind the curtain for computing atlas ; hence, you must first setup your environment for working with aneto – see page 20 of the [Aneto user manual](http://webdav.cnrm.meteo.fr/public/cti/Documentation/Cluster/aneto_v2.2.pdf)
    * this implies that all data must be available on the CNRM Lustre /cnrm
    * this also implies that, when cloning using git, the target directory must be on /cnrm
1. Locations for atlas and climaf cache are set in file **locations.py** (at C-ESM-EP root) ; see comments there ; default values are :
    * All atlas : `/cnrm/est/USERS/username/NO_SAVE/C-ESM-EP`
    * Climaf cache : `/cnrm/est/USERS/username/NO_SAVE/CESMEP_climaf_cache`
1. Atlas will be displayed in browser using urls such as ‘file:///’ (rather than http://); this because there is no uniform way across teams to use a file system which would be accessible by an http server
1. The reference observations datasets are a copy of those on Ciclad, which is updated from time to time (it is located at `/cnrm/est/COMMON/climaf/reference_datasets_from_IPSL`)
1. For now :
    * some components of 'standard_comparison' are not yet working : Monsoons, ORCHIDEE, ParallelCoordinates_Atmosphere, ENSO
    * This C-ESM-EP copy uses a CliMAF version derived form version 1.0.3, which is a bit behind the version available at CNRM; CMIP6 data organized according to CMIP6 DRS on /cnrm/cmip6 are configured 
    * An additional feature is available in that C-ESM-EP version : you can de-activate a component by un-setting read permission on the corresponding directory or params.py file
`