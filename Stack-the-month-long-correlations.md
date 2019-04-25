At this point we have month long cross correlations for all station-station pairs. Next, we need to stack these station station pairs over all months and then fold the positive and negative parts of the resulting stack to get just a positive cross correlation (see Bensen et al. 2007 for details). 

Edit the script Stack_Month_Correlations.sh with the path to the correlations directory  
This script requires a param file on input, an example of which is provided. See the script for details of what this file must contain. 

This script wraps the C code Stack_RP_with_IO.exe (source: stack_rp_with_io.c)
Running the script will stack all of the month long station-station pair cross correlations over the entire period of interest. 
 
There is also a collection of scripts for plotting a record section of these stacked cross correlations. The workflow is a little convoluted and could do with improvement: 

-  Edit the path to the data directory containing the cross correlations you want to plot in the script **readfiles_inorder.sh**. 

- Ensure that the python script **select_files_to_read.py** is in the same directory: This selects a representative subset of cross correlation files and generates a sac macro called **rstations.m**, which reads in this subset of files in distance order and allows you to make a record section in SAC (recommend to use SAC SSS toolkit). 

- Be sure that the sac macro **getsacdist.m** is placed in the data directory with the cross correlation files. 

Run **Cut_to_SYM_comp.sh** after editing the path to the data directory in its first line. This averages (folds) the causal and acausal parts of the spectra to produce a one sided spectrum.

It’s a wrapper for the C code Cut_To_Sym_Comps.exe (source: cut_to_sym_component.c). 
