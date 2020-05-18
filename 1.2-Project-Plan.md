## Project Plan

### Aim
The aim of this project is to re-analyze the data used in the paper _Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”_ (Thrash et al.) and see how their results compare to the ones generated. This will hopefully answer the question of what bacterioplankton lineages preside in the low-oxygen areas of the northern Gulf of Mexico, and what their respective metabolic roles are.

Because of time constraints and lack of storage space, the project will only be performed on a subset of the total data. This means that generated results will differ slightly from the ones in the paper as it might change the number of species found and the completeness of the assembled genomes.

### Analyses
Discaimer: Most of the following analyses will be run on the UPPMAX cluster with 2 allocated cores.

The subset that the project will work on has already been trimmed and curated a bit. This means that softwares such as Trimmomatic won’t be necessary as a first step on the data, and we can go directly to a reads quality control. **FastQC** is planned be to used for this purpose, with an estimated running time of ~15 min within UPPMAX.

The next step would be the assembly of the metagenome with the help of **Megahit** which is especially designed for metagenomic purposes. The estimated running time of this step is ~6 hours when running with 2 cores from UPPMAX.

A quality check of the assemblies will be performed by **Quast**. This will give qualitative statistics such as N50, assembly length, and so on. The estimated running time for this is 45 min.

The newly generated assembly will then be binned in order to classify the contigs to different genomes. **Metabat** will be able to do this in less than 30 min when running on UPPMAX.

A quality check of these bins will be performed with **CheckM**, which has a range of tools that will be able to assess the quality of the generated bins. The software was also extensively used in the original paper. The running time is estimated to be ~2 hours.

The next step in the process is to perform the functional annotation on the completed set of genomes. The software pipeline **Prokka** is a good alternative for this as we only will work with bacterial genomes. It performs both structural and functional annotation, and is estimated to take ~1 hour.

Phylogenetic analyses are very useful in metagenomic studies for revealing the evolutionary history of the observed species, and is a major part of the original paper. But the project will not go as in-depth and will instead perform a more basic variant with the software **Phylophlan**. This is a computational pipeline for reconstructing phylogenetic trees based on whole-genome sequence information, and is especially fit for metagenomic analyses. The estimated running time is ~6 hours.

The last basic analysis step will be to perform an analysis of activity (expression level) of the created bins. The first step of this is to trim the given RNA sequence data (metatranscript) from the residual traces of the RNA-seq (illumina). This will be done with the **Trimmomatic** software. 

The expression level will then be assessed by aligning the transcripts to the bins (called mapping). **BWA** will be used for this purpose as no exon-intron structure will be present on the data, and because the original paper used it. The estimated running time is 4-6 hours.

The amount of reads that map to specific genes/bins will give a representation of the expression level. The counting of this will be done with the python package **HTSeq**. 

Depending on the amount of time left, 2 extra analyses might be performed. What these analyses are will be determined on a later date, but some of the candidates are: metabolic pathway reconstruction, abundance of different organisms/bins, analysis of expression data of chosen gene groups, refined taxonomic ID.

### Time frame and dates
The project has 2 months to be completed and should meet the following deadlines:
* Project planning (30/3)
* Assembly (17/4)
* Binning (23/4)
* Bin quality assessment + annotation (29/4)
* RNA mapping (5/5)
* Phylogeny (8/5)
* Extra analyses? (20/5)
* Oral presentation (28-29/5)

All goals should ideally be met a day or two before the deadline.

### Types of data
The data used will be metagenomic and metatransciptomic sequences. These has a nature of being very large files as they contain the genome of several species, and thus the project will only use a subset of the original dataset. The results will differ from the paper because of this, but the running time will be significantly improved. However, the data can still quickly increase in size as a result of the analyses performed, and the amount of free storage must always be monitored.

### Organization
There will be a metadata file describing the raw data from the paper. This will be in a .csv or .tsv format but may be created in Excel.

The working directory will be organized in a way that separates code and data. The data subfolder will also separate the raw data, metadata and newly generated data. The code and analysis settings will be connected to this remote repository. The names of folders and files will be as informative as possible and might use a numbering system in the order of which things are performed.

The storage of the working directory will probably be an obstacle during the project as only 32 Gb is available. Shortcuts to the raw data will be implemented to help with this (it lies in a remote directory) and all large data files will be compressed when stored.
