The script **Select_Dispersion_SNR_DIST.sh** will select the dispersion curves associated with station-station paths with particular characteristics and put them in a format that is used by the ITOMO inversion code, which makes the phase and group velocity maps. 

Edit the input directory (where the FTAN results are), output directory (where the ITOMO is to be run), the minimum and maximum period to extract and other parameters. 

Notice reference to the python code **generate_sacfilelist.py**, which makes a list of the sac files used in the FTAN workflow (needed for ITOMO). This is just there so that the user doesn’t need to copy the earlier generated Sacfilelist into the newly created output directory.  

The most important function of this code is to select dispersion curves based on station-station distance and signal to noise ratio. See Porrrit et al. (2016) for a discussion about what values to use. The Alaska project used a minimum SNR or 10 and minimum station distance of 3 wavelengths.  

**ALERT: These numbers must be changed on line 273 of BOTH of the c codes select_dispersion_snr_and_dist_group_only.c and select_dispersion_snr_and_dist_phase_only.c. This is not ideal and could be easily be fixed so that these code read in these values as user input. **
