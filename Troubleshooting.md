This section contains random issues that have arisen, so something here may be helpful. 

# No assembly-reads in folder 

This happens usually at the remove duplicates or paired-end read merging step because of insufficient memory. Some samples might need more memory because of: high or low sequencing depth, degradation in the sample, or a whole lot of data. I have found that I need up to 100 gb of memory to process these difficult samples. 