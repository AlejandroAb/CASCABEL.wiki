# Welcome to the CASCABEL wiki!
## Introduction
During bioinformatic analysis, we often have to deal with large data sets, sometimes even with multiple large data sets. Good scientific practice requires that all the steps of the analysis can be reproduced, which is only possible if all steps have been properly documented. In addition, the same analyses might have to be applied to different data sets to compare results from one data set to results from another. Structured work-flows facilitate assuring reproducibility and comparability of analysis.

The pipeline was designed for short read high-throughput sequence data. It covers quality control on the fastq files, assembling paired-end reads to fragments (it can also handle single end data), splitting the libraries into samples, OTU picking and taxonomy assignment. Besides other output files, it will return an OTU table.
The pipeline can be customized to work on different marker genes, reference data bases and applying a range of different methods for e.g. picking OTUs. Many steps are based on QIIME scripts and the full functionality of these scripts is available to the user.

Snakemake creates a DAG (directed acyclic graph) of jobs, representing all the rules, This DAG can slightly differ within different pipeline executions, this, according to the use of certain flags explained hereunder.

## Configuration

If the analysis you are planning to run, contains more than one library, yo need to perform this step, otherwise you can skip to the step next step "2.4 Configuration file"

This step consists of creating the directory structure and linking the raw data to the right places within this structure, for a multi library run.
For this, we are going to execute the init_sample.sh script. The script needs 5 arguments, in the exact same order as follows:

+ The name of the project
+ The name of the library
+ Full path to barcode data file
+ Full path to forward raw reads
+ Full path to reverse raw reads

Example:

`$ Scripts/init_sample.sh Project_Name Library_name /full/path/to/barcode/file.tsv /full/path/to/raw/fw_reads.fq /full/path/to/raw/rv_reads.fq`

This step is executed internally while analyzing a single amplicon sequencing library, however, for multy library analysisis it is needed to do it manually for all the libraries the user want to run. In order to do so, run the same script, with the same project name but different library name and different absolute paths pointing at the proper barcode data file and raw reads.
At the end you should have a directory structure similar to the following:
```javascript
 <PROJECT_NAME>
├── metadata
│   └── sampleList_mergedBarcodes_<SAMPLE_NAME>.txt -> /path/to/barcode/file.tsv
└── samples
    └── <SAMPLE_NAME>
        └── rawdata
            ├── fw.fastq -> /path/to/raw/data/fw_reads.fq
            └── rv.fastq -> /path/ro/raw/data/rv_reads.fq
```
If your data is already demultiplexed and you want to run the pipeline for more than one sample, yo need to do a similar step, but instead of using the init_sample.sh you need to use the init_sample_dmx.sh script and provide the following fields:

+ The name of the project
+ The name of the library
+ Full path to forward raw reads
+ Full path to reverse raw reads

### The configuration file (config.yaml)