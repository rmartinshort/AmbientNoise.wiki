The next stage is dependent on what you intend to do. There are multiple pathways:

- Ambient noise phase velocities to Vs with depth (this page)  
- Combining ambient noise and teleseismic surface wave phase velocities to make a Vs with depth model   
- Combining the former with receiver functions  

In the first case, the aim is to use the phase velocities output from the ambient noise processing to produce a model of Vsv as a function of depth. To do this, we consolidate the phase velocity maps into a single database, define a 2D grid in latitude and longitude and then extract phase and group velocities as a function of period at each point in the grid. We then use the Computer Programs in Seismology (CPS) Surf96 software to invert these dispersion curves for Vsv as a function of depth at a series of 1D profiles. The velocity values from these profiles can then be interpolated to form a 3D model. 

Stage 1:  
Run Consolidate_dispersion_curves.sh (or **Consolidate_dispersion_curves_phase_only.sh**), after having given the boundaries of the region of interest (should be the same or smaller than the inversion region). Give the path the the .1 files produced by the previous stage. This code will run a gmt surface on each of these files and then extract points to a database, which can be named in the script

Stage 2:  
A database file will be produced. This is just a convenient way of packaging all the location and phase information from the phase velocity grids in one place
At this stage, it is recommended that you copy the .db file to a local machine (if working on the department machines) and continue work here. This will make it easier for you to display the results

Stage 3:   
Run **Convert_to_Hermann_phonly.sh**, which must be supplied with the name of the database output from the previous step and the name of the folder inwhich you want the output to be placed. This will run the executable “dispersion_db_to_hermann_phv.exe”, which will produce one folder per grid point and generate a the phase velocity with depth profile at each of them. Note that in the joint inversion workflow this code has been replaced with a matlab script called **dispersion_db_to_hermann_input.m**

Stage 4:   
Run the inversion of Vs as a function of depth. This is done inside each of the directories made by the previous code. To do this, run a script like **CPS_invert_ph_ALL.sh**. You will need to generate your own script specific to your project and look in detail at the CPS surf96 manual as there are a lot of parameters that can be adjusted here. 

Stage 5:  
To recombine all the Vs with depth profiles into a 3D model, start by running create_3d_mod.sh. This takes in the name of the folder containing all the Hermann directories. It loops though the output made by the CPS codes and consolidates is into a single file.    

Stage 6:   
To make the final, smoothed 3D model, you will need to run the matlab script **interp_0.1.m**. It takes in the name of the file produced by the previous stage and will output a smoothed version. Slices through this version can be generated ready for plotting.  
