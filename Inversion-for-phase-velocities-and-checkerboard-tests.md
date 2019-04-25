Relevant papers: 
- Barmin et al. (2011) 

The next step is to use the phase velocity inversion code to invert these station-station-velocity measurements as a function of period to 2D maps of phase velocity as a function of space for each period of interest. This is done with the a ray-theoretical surface wave tomography program, an (outdated) version of which can be found here http://ciei.colorado.edu/Products/. The readme for this version may be helpful, but the code available from this site is outdated and should not be used. Use the one in this repo, or (better), contact the authors to see if they have a newer version. 

Go to the output directory from the previous step and make a file called contour.ctr, an example of which is shown below. This defines the model box where the inversion is to be done 

100.0 10.0    
4    
196.0 56.0    
196.0 70.5    
231.0 70.5   
231.0 56.0   
4     
1    2    
2    3    
3    4    
4    1    

Copy the scripts **Run_TomoLoop.sh** and **Run_Tomo.sh** to this directory. 

**Run_Tomo.sh** contains parameters for the tomography - the boundary box coordinates, the increment, and the smoothing/damping parameters. Variation of parameter alpha has the greatest effect and should be experimented with. 

**Run_TomoLoop.sh** Is the main driver script and contains parameters set up for the tomography and the checkerboard test. 

The c-code ‘create_ant_checkerboard’ is run to make the input checkerboard pattern. 

Use the scripts **AutoTomoLoop.py**, **Run_TomoLoop_auto.sh** and **Run_Tomo_auto.sh** to loop through a range of inversion parameters and produce a new set of files for each one.  

The outputs from itomo are as follows:  

data[period]s_[gp/ph].txt_[period].1 : file in format lon lat vel  

Examples of the other files (at period of 37 s)  
data37s_ph.txt 
data37s_ph.txt_37.1_%_  
data37s_ph.txt_37.azi  
data37s_ph.txt_37.prot  
data37s_ph.txt_37.rea  
data37s_ph.txt_37.res  
data37s_ph.txt_37.resid   

Temp_data19s_gp.txt.grd - netcdf file generated from the .1 output 

Checkerboard.22.ph.dat - input checkerboard pattern  
Temp_rays.16.ph.dat.grd - output checkerboard recovery  
