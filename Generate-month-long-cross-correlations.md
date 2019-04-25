The data downloaded and processed by the previous step takes the form of SAC files containing the spectra of day-long timeseries of ambient noise. The next step is to cross-correlate all the station pairs. The scripts needed for this are in the Xcorr folder.

Edit the script **Run_Pack_Correlate.sh** with the path to the data directory, and with the years/months of interest. This script is a wrapper for the following
- **Pack_Spectrums.sh**, which runs the C code Pack_Spectrums.exe, which prepares the specra produced in the previous stage for cross correlation for cross correlation on a month-by month basis. 
- **Run_Correlate_Single_Spectra.sh**, which runs the C code Cor_Single_Spect.exe. This creates a station-station correlation for one month’s worth of data, in the frequency domain. The data then returned to the time domain and written as month long sacfiles.  

When **Run_Pack_Correlations.sh** is run, a directory called COR is generated and the cross correlation data is arranged in the format year/month. The cross correlations contain both causal and acausal components, which represent energy travelling in opposite directions between the stations. Typically the causal and acausal pulses will not be identical because the distribution of noise sources with backazimuth is not homogenous.  

It's possible to plot the month-long cross correlations with the script **plot_two_sided_month_Xcoors.py**, running as follows: 

./**plot_two_sided_Xcoors.py** -indir [path to month cross correlations]
