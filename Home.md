## Codes for Ambient noise tomography and joint inversion for Vs with depth along with receiver functions and earthquake surface waves

Note that this is not a fully functioning package. Rather, its just a repository for the latest versions of codes and scripts used to produce the tomographic models described by [Martin-Short et al. (2018)]. Source codes for all software needed to produce phase velocity maps using ambient noise are included here, although the FTAN and ITOMO components have only been compiled in the Berkeley Seismolab machines (lx3-5).  

In order to complete the full workflow, you will need the [ASWMS](https://github.com/jinwar/matgsdf) software package (for producing phase velocity maps from earthquake surface waves), [Computer Programs in Seismology (CPS) suite](http://www.eas.slu.edu/eqc/eqccps.html) for the inversion codes SURF96 and JOINT96 (see the CPS tutorial for some examples) and [Funclab ](https://robporritt.wordpress.com/software/) to process receiver functions. 

Also note that you will need the following installed in order for these codes to work:

- Python (most of the scripts were written in 2.7, so note this if you are using 3+). 
- IRIS FetchData PERL script - this is used here as an alternative to 
ObspyDMT to fetch continuous data. To obtain, download the latest version of the script from https://seiscode.iris.washington.edu/projects/ws-fetch-scripts/wiki and set the appropriate path. Note that this gets updated regularly and that old versions of the script might fail to download all the requested data.   
- mseed2sac code, obtainable from https://github.com/iris-edu/mseed2sac. This should be easy to compile - just type ‘make all’ and then set the path.    
- The Generic Mapping Tools (v5+). Note that some scripts were written for v4, so you may need to updated them. 
- Seismic Analysis Code (SAC). 


 