#create new environment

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
