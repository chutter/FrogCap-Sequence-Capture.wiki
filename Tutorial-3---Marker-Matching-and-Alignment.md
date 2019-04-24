
*** STILL A WORK IN PROGRESS

This tutorial will guide you through matching assembled contigs to the target markers and next aligning each marker. 

## Target Marker Matching [R script 03_Probe_Matching.R]

After assembly, confirm that each sample folder has a new "assembled-contigs" folder present. In this folder are two files: the "_contigs.fa" file are the Spades assembled contigs while the "_dipcontigs.fa" file are the regular contigs where contigs from the same haplotype are merged together to create a "haplocontig" from the Dipspades function of Spades. The dipcontigs are typically used in this pipeline, as it prevents data from being discarded for having the appearance of a paralog. However, the pre-merged contigs are available also. 

```

     /Sample_Name_ID
      ├── /reports
      ├── /assembled-contigs *** NEW
      │   ├── Sample_name_ID_contigs.fa *** NEW
      │   └── Sample_name_ID_dipcontigs.fa *** NEW
      ├── /assembly-reads
      ├── /cleaned-reads-snp
      └── /raw-reads-symlink

*/ denotes directory

```

Once you confirm that the assembly finished properly for each sample, check the "Project_Name" directory to check that the "Assembled_Contigs" folder is present and contains all of the samples that were assembled in the previous step. This is also the point where additional contigs from other assembly runs can be added in, as the sample contigs placed in the "Assembled_Contigs" folder will be the samples used for sequence alignment. 


```

     /Project_Name
      ├── /Assembled_Contigs *** NEW
      │   ├── Spinomantis_elegans_CRH111.fa *** NEW
      │   ├── Boophis_burgeri_CRH0481.fa *** NEW
      │   ├── Aglyptodactylus_securifer_CRH1644.fa *** NEW
      │   └── Mantidactylus_femoralis_CRH2340.fa *** NEW
      ├── /raw_data
      ├── File_rename.csv
      ├── /FrogCap_Files
      └── /Processed_Samples

*/ denotes directory

```

Once all the data is together in the "Assembled_Contigs" (or other folder), everything is ready for target marker matching. This step uses BLAST and the target marker fasta file to match each samples' contigs to the target markers. This script will detect and save paralogs separately and create a single large fasta file of all the samples' matching contigs renamed to the target marker for alignment in the second step. 

First, locate the target marker fasta file (i.e. "Master_Hyloidea_All-Markers_Apr21-2019.fa"), which will very soon all be publicly available. Second, edit the "03_Probe_Matching.R" R script, which will have this section: 


```

##########################################################################################################
#Parameter setups. Only edit values here. 
##########################################################################################################

#This script does the following:
#1. Matches the loci to the contigs, saves them to a new file
#2. Also finds the potential paralogs, removes them, and saves them to a separate file

#Set up directories
threads<-"6" #threads, keep quotes
contig.save<-"Project_Name"  #This is your save name for the big contig match file

#CLUSTER directories
work.dir<-"/home/username/Main_Project_Directory" #Your main project directory 
proc.dir<-"/home/username/Main_Project_Directory/Processed_Samples"
contig.dir<-"/home/username/Main_Project_Directory/Assembled_Contigs"
loci.file<-"/home/username/Main_Project_Directory/SELECT_YOUR_MARKER_FILE.fa"

```

When finished editing, run the script using the "Rscript" terminal command which installs alongside R. This can be done manually in the terminal window or added as the command in a cluster file. 

```

> Rscript 03_Pre_Process_Reads.R

```

Show example of output files and explain them. 

```

     /Sample_Name_ID
      ├── /reports
      ├── /assembled-contigs *** NEW
      │   ├── Sample_name_ID_contigs.fa *** NEW
      │   └── Sample_name_ID_dipcontigs.fa *** NEW
      ├── /assembly-reads
      ├── /cleaned-reads-snp
      └── /raw-reads-symlink

*/ denotes directory

```

## Target Marker Alignment [04_Marker_Alignment.R]

Insert explanation here for the next section 


```

##########################################################################################################
#Parameter setups. Only edit values here. 
##########################################################################################################

#Parameters
threads<-"8"
min.taxa<-3 #min number taxa to keep an alignment

#Cluster dirs
species.loci<-"CONTIG-FILE-FROM-PREVIOUS-STEP.fa"  #The contig file output by the previous script 
work.dir<-"/home/username/Main_Project_Directory"
loci.file<-"/home/username/Main_Project_Directory/SELECT_YOUR_MARKER_FILE.fa" #Target loci file
out.dir<-"/home/username/Main_Project_Directory/Alignments" #The name of the output directory


```


When finished editing, run the script using the "Rscript" terminal command which installs alongside R. This can be done manually in the terminal window or added as the command in a cluster file. 

```

> Rscript 01_Pre_Process_Reads.R

```

Show example of output files and explain them. 


Finally, before running the FrogCap pipeline scripts, the input files must be organized in a specific way. First, create a directory and name it after the project name. Second, put the newly created "File_rename.csv", the downloaded and unzipped folder of "FrogCap_Files", and finally the demultiplexed raw reads in a folder named "raw_data". An example of the file structure is shown below.


```
     /Project_Name
      ├── /raw_data
      │   ├── Spinomantis_elegans_CRH111_R1.fastq.gz
      │   ├── Spinomantis_elegans_CRH111_R2.fastq.gz
      │   ├── Boophis_burgeri_CRH0481_R1.fastq.gz
      │   ├── Boophis_burgeri_CRH0481_R2.fastq.gz
      │   ├── Aglyptodactylus_securifer_CRH1644_R1.fastq.gz
      │   ├── Aglyptodactylus_securifer_CRH1644_R2.fastq.gz
      │   ├── Mantidactylus_femoralis_CRH2340_R1.fastq.gz
      │   └── Mantidactylus_femoralis_CRH2340_R2.fastq.gz
      ├── File_rename.csv
      └── /FrogCap_Files

*/ denotes directory

```



When finished editing, run the script using the "Rscript" terminal command which installs alongside R. This can be done manually in the terminal window or added as the command in a cluster file. 



The Assembly run generated a statistics file in the "reports" folder and a new folder "assembled-contigs". This folder has two new files: the "_contigs.fa" file are the Spades assembled contigs while the "_dipcontigs.fa" file are the regular contigs where contigs from the same haplotype are merged together to create a "haplocontig". 


These two scripts can be run on any number of samples in any combination. However, when done with Tutorial 1, you will need to select your definitive sample set for alignment for Tutorial 2. 

 Yaaasss