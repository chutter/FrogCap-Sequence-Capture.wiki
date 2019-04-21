
## Required software 

The FrogCap pipeline uses R as a wrapper to run multiple programs across all of the samples in the dataset, rather than on at a time. It also organizes and moves files around, deletes temporary files, and keeps your data and workflow organized. Later tutorials in the pipeline will use specific packages from R and BIOCONDUCTOR. 


1. The main scripting language used for this pipeline: 

* **R statistical software**: https://www.r-project.org

2. Removal of adapter contamination and low quality bases:

* **Fastp**: https://github.com/OpenGene/fastp

3. Set of tools including short read matching and other processing tools: 

* **bbtools**: https://jgi.doe.gov/data-and-tools/bbtools/

4. Program that assembles short-read Illumina read data into contigs: 

* **Spades**: http://cab.spbu.ru/software/spades/

5. Essentially a program and package manager. Especially useful for switching between different environments where programs can have conflicting dependencies, and using R on a cluster. Above, fastp can be downloaded through anaconda, while the remaining programs should be downloaded and installed via the programs' instructions. Finally, the programs being used should be placed into your $PATH (i.e. .bash_rc file). 

* **anaconda**: https://www.anaconda.com/distribution/


## Download and organize required files

DOWNLOAD HERE

Note the probe set and version you are using in the "Probe_Sets" folder, and use those locus files only. The "Contamination_Genomes" folder contains genomes of potential contaminants from outside organisms. If you do not wish to use these, just delete or not include the folder and the scripts will ignore that step (not recommended).  


## Create new anaconda environment

conda create --prefix $WORK/conda/FrogCap

source activate /panfs/pfs.local/work/bi/c111h652/conda/FrogCap

#=setup channels (has to be in this order)

conda config --add channels bioconda

conda config --add channels conda-forge

conda config --add channels defaults

#install R 

conda install -c r r-base


conda install -c bioconda fastp

conda install -c bioconda bioconductor-genomicranges
