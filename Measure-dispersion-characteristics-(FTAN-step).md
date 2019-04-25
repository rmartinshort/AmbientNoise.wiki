Relevant papers: 
- Bensen et al (2007) 
- Dziewonski et al. (1969)  
- Levshin et al. (1992) 
- Levshin & Ritzwoller (2001) 

To determine the dispersion characteristics (i.e the group and phase velocities as a function of period for each station-station pair) we use the FTAN method, as implemented by the following codes http://ciei.colorado.edu/Products/.  

The procedure uses the multi-filter technique described by Dziewonski et al (1969) to measure the group velocity as a function of period from each one-sided cross correlation function. It then uses the phase matching filter technique described by Levshin & Ritzwoller (2001) to improve the group velocity curve. Consult Bensen et al (2007) for a description of how phase velocities are determined.  

Generate an example dispersion curve from a 1D model: edit the script Generate_dispersion.sh and specify the input 1D model and coordinates of the point at which you want to generate the velocity model (this shouldn’t matter since we’re dealing with a 1D earth). Ensure that the python script **Extract_example_dispersion_curve.py** is in the same directory: This will generate example group and phase velocity curves. The python script can be edited to output Rayleigh or Love wave group or phase velocities, but for the Alaska project we were only interested in Rayleigh phase velocities. The file output from this script should be renamed phase_prediction.dat and placed in the SYM directory where the one sided XC files are. 
Edit the script Run_FTAN.sh with the desired parameters. Look at the readme for the FTAN code to get a better sense of what they mean. Experience has found that variations of the parameters in the highlighted parameter block in the script does not change the results much.  

**Note that the code cannot currently be run on lx4 or lx5 because of a library linking issue. We should try to fix this in the long term. Use lx3 for now.**   

The code can be instructed to output frequency-energy maps, which can be plotted using the script **Energy_analysis.py**. Again, this will prompt the user for a path to the directory containing the FTAN output, and will produce one energy map for each station-station path. 

In the Alaska project, it was found that a new starting phase velocity curve (recall this is labelled phase_prediction.dat) can be produced by plotting all the phase velocity curves predicted by the FTAN and then determining a mean (this was done by eye, but an automated procedure might be useful). The script **Dispersion_analysis.py** was used for this.   

NOTE: In the Alaska project, if was found that some station-station paths produced ‘streaks’ or artifacts in the phase velocity inversion. This was due to a small number of isolated stations that lay way outside the region of interest. To select paths between stations within a region, the script Remove_paths.py was run. This makes a new directory region_files in the SYM directory and moves all the relevant XC SAC files in there. Then the FTAN can be run on those in way described above. 