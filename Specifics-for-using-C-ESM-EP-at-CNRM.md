See [[ C-ESM-EP doc home page | https://github.com/jservonnat/C-ESM-EP/wiki#welcome-to-the-c-esm-ep-wiki]] first.


As of August, 14th, 2018, C-ESM-EP runs at CNRM, out of the box, as described in [[The-C-ESM-EP-in-a-nutshell]], with few specifics :
1. The git repository to clone is /cnrm/est/USERS/senesi/C-ESM-EP/C-ESM-EP (note : quite soon, it will rather be a branch of the C-ESM-EP githib repository)
1. It uses cluster **aneto** behind the curtain for computing atlas ; hence, you must first setup your environment for working with aneto – see page 20 of the [Aneto user manual](http://webdav.cnrm.meteo.fr/public/cti/Documentation/Cluster/aneto_v2.2.pdf)
1. This implies that all data must be available on the CNRM Lustre /cnrm
1. Atlas can be displayed in browser using url such as ‘file:///’ ; this because there is no uniform way across teams to use a filesystem which would be accessible by an http server
1. Locations for atlas and climaf cache are set in file locations.py (at C-ESM-EP root) ; see comments there ; default values are :
    * All atlas : `/cnrm/est/USERS/username/NO_SAVE/C-ESM-EP`
    * Climaf cache : `/cnrm/est/USERS/username/NO_SAVE/CESMEP_climaf_cache`
1. For now :
    * some components of 'standard_comparison' are not yet working : Monsoons, ORCHIDEE, ParallelCoordinates_Atmosphere, ENSO
    * This C-ESM-EP copy uses a CliMAF version derived form version 1.0.3, which is a bit behind the version available at CNRM
    * A few additional features are available in that C-ESM-EP version : you can de-activate a component by un-setting read permission on the corresponding directory or params.py file