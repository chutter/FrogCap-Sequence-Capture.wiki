# Tutorial 1: Data processing 

This section will guide you through the processing of your raw data into assembled contigs for each of your samples. 


## Prerequisite software 

The FrogCap pipeline uses R as a wrapper to run multiple programs across all of the samples in the dataset, rather than on at a time. It also organizes and moves files around, deletes temporary files, and keeps your data and workflow organized. Later tutorials in the pipeline will use specific packages from R and BIOCONDUCTOR. 


The main scripting language used for this pipeline: 

**R statistical software**: https://www.r-project.org

Removal of adapter contamination and low quality bases:

**Fastp**: https://github.com/OpenGene/fastp

Set of tools including short read matching and other processing tools: 

**bbtools**: https://jgi.doe.gov/data-and-tools/bbtools/

Program that assembles short-read Illumina read data into contigs: 

**Spades**: http://cab.spbu.ru/software/spades/

Essentially a program and package manager. Especially useful for switching between different environments where programs can have conflicting dependencies. 

**anaconda**: https://www.anaconda.com/distribution/


## Create simple configuration file

The configuration file is quite simple for the FrogCap pipeline to function properly, and can even be excluded. Fastp trims the raw reads of adapters without needing a file of adapter sequences or barcodes, as it can detect adapter contamination algorithmically. 

This is the "File_rename.csv" file, which has only two columns: File and Sample.

The "File" column: the unique string that is part of the file name for the two read pairs, while excluding read information. Example:

> ``Genus_species_sample-no1_L001_R1.fastq.gz``

> ``Genus_species_sample-no1_L001_R2.fastq.gz``

Are the two sets of reads for a given sample. Your "File" column value would then be:

> ``Genus_species_sample_no1``


The "Sample" column: What you would like your sample name to be. This will be used up to alignments and trees. Ensure that your samples all have unique names and are not contained within each other (e.g. Genus_species_0, Genus_species_01). Also exclude special characters and replace spaces with underscores. Hyphens are also ok. 
In this example, the "Sample" Column would be: 
>
>Spinomantis_elegans_CRH111
>

All put together:


File | Sample
------|:--------:|
Genus_species_sample_no1 | Spinomantis_elegans_CRH111
Genus_species_sample_no2 | Aglyptodactylus_securifer_CRH1644
Genus_species_sample_no3 | Boophis_burgeri_CRH0481



## Raw data input 

#Step 3: put Contamination_Genomes folder somewhere and note the directory.




## Prepare sample name file 



##