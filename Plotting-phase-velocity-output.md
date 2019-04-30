Some projects may choose to stop here, plot the phase velocity outputs and begin interpretation of them. There are various .sh and python scripts in the Plotting directory that can be consulted.    

- **map_SS_paths.sh** (should be in the same directory as **Extract_paths.py**)   

This accesses the .txt files produced for each period and makes a GMT map of the station-station paths that were used in the phase velocity inversion. This will give some sense of the most believable parts of the maps.    

- **convert_to_perturbation.py** (the phase velocity curve used as a reference in the inversion must be present, and named Mean_phase_vel_prediction.dat)    

This will create new .grd files in percentage perturbation from the mean velocity at each named period
Phase_observations.sh / Phase_observations_pert.sh / map_phase_vel.sh.     

GMT scripts for plotting the phase velocity maps. See comments in the scripts for more information.   

- ** Generate_colscheme.py **    
 
Called from the plotting scripts to generate a colorscheme that spans the selected min-max color values.  

