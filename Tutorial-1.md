# Tutorial 1: Data processing 

This section will guide you through the processing of your raw data into assembled contigs for each of your samples. 


## Prerequisite software 

Removal of adapter contamination and low quality bases:
**Fastp**: https://github.com/OpenGene/fastp

Set of tools including short read matching and other processing tools: 
**bbtools**: https://jgi.doe.gov/data-and-tools/bbtools/


## Create simple configuration file

The configuration file is quite simple for the FrogCap pipeline to function properly, and can even be excluded. Fastp trims the raw reads of adapters without needing a file of adapter sequences or barcodes, as it can detect adapter contamination algorithmically. 

This is the "File_rename.csv" file, which has two columns: File and Sample.
#Column File = the unique string that is part of the file name for the two read pairs. 
#Column Sample = what you want the new name to be called. 

> File Sample
CRH_17_TAAGCGTT-AACCGAGA	Aglyptodactylus_australis_CRH698
CRH08_AACGTGAT-AGTGGTCA	Aglyptodactylus_securifer_CRH1644
CRH49_AGGCTATA-TCCAGTCG	Blommersia_blommersae_CRH523
CRH50_GCCTCTAT-TAGTCTTG	Blommersia_grandisonae_CRH792




## Raw data input 


## Prepare sample name file 



##