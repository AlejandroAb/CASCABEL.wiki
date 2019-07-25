# CASCABEL WIKI
## Introduction
During bioinformatic analysis, we often have to deal with multiple large data sets. Good scientific practice requires that all the steps of the analysis can be reproduced, which is mainly possible if all steps have been properly documented. In addition, the same analyses might have to be applied to different data sets to compare results from one data set from another. Structured work-flows facilitate assuring reproducibility and comparability of analyses.

The pipeline was designed for short read high-throughput sequence data. It covers quality control on the fastq files, assembling paired-end reads to fragments (it can also handle single end data), splitting the libraries into samples, OTU picking and taxonomy assignment. Besides other output files, it will return an OTU table.

CASCABEL can be customized to work on different marker genes, use different reference databases and applying a range of different methods for e.g. picking OTUs. Many steps are based on different public tools, among them, some [QIIME](http://qiime.org/) scripts and the full functionality of these scripts is available to the user.

## Configuration

### Mapping file

If you are going to perform demultiplexing of your libraries, is very important to supply your mapping file between the barcodes used and its samples.

This file is in compliance with Qiime's mapping file, and therefore needs the following [format](http://qiime.org/documentation/file_formats.html#mapping-file-overview).

This mapping file is validated during the pipeline execution. To see what validation criteria are taken into account, please check the following [link](http://qiime.org/scripts/validate_mapping_file.html).

### Initialize structure for multiple libraries

If the analysis you are planning to run, contains more than one library, you need to perform this step, otherwise, you can skip to the next step "Configuration file"

This step consists of creating the directory structure and linking the raw data to the right places within this structure for a multi library run.

For this, you need to execute the init_sample.sh script. The script needs 5 arguments, in the exact same order as follows:

+ The name of the project
+ The name of the library
+ Full path to barcode data file
+ Full path to forward raw reads
+ Full path to reverse raw reads

Example:

`$ Scripts/init_sample.sh Project_Name Library_name /full/path/to/barcode/file.tsv /full/path/to/raw/fw_reads.fq /full/path/to/raw/rv_reads.fq`

This step is executed internally while analyzing a single amplicon sequencing library, however, for multi library analysis it is needed to do it manually for all the libraries the user want to run. In order to do so, run the **same script**, with the **same project name** but **different library names** and off course, **different absolute paths** pointing at the proper barcode data file and raw reads.

After running the script, you should have a directory structure similar to the following:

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
If your data is already demultiplexed and you want to run the pipeline for more than one pair of fastq files, you need to do a similar step, but instead of using the init_sample.sh you need to use the init_sample_dmx.sh script and provide the following fields:

+ The name of the project
+ The name of the library
+ Full path to forward raw reads
+ Full path to reverse raw reads

### The configuration file (config.yaml)

Once that you have all your files in place and directory structure (only for multiple libraries), you need to edit the configuration file [config.yaml](../blob/master/config.yaml). This configuration is one of the most important steps, since it encapsulates the workflow behavior and all the parameters to be applied to each rule.

The configuration file is written in [YAML language](http://yaml.org/). YAML™ is a human-friendly, cross language, Unicode based data serialization language designed around the common native data types of agile programming languages.

In this file, you only need to overwrite settings according to your needs, most values are already pre-configured. It is very important to keep the indentation of the file (don’t change the tabs and spaces), as well as the name of the parameters/variables. But you can change the values of the parameters to deviate from the default settings. Any text after a hash tag is considered a comment and will be ignored by snakemake. 

#### General parameters section

The general parameters section defines variables that are global or general for the complete work-flow execution, as well as extra information for the report generation.

In this section, the project name and the library names are the only mandatory values for both execution types (multiple libraries and single library) that you need to change. In order to do this, open the file with any text editor and set the values for the PROJECT and LIBRARY variables:

```yaml
#------------------------------------------------------------------------------#
#                             Project Name                                     #
#------------------------------------------------------------------------------#
# The name of the project for which the pipe line will be executed.            #
#------------------------------------------------------------------------------#
PROJECT: "PROJECT_NAME" 

#------------------------------------------------------------------------------#
#                               LIBRARY                                        #
#------------------------------------------------------------------------------#
# SAMPLE/LIBRARY you will like to include on the analysis                      #
#------------------------------------------------------------------------------#
LIBRARY: ["NIOZ_XX"]
```
In the case that you want to run the pipeline for multiple library analysis, make sure to make the correct match between the project name and the libraries used with the init_sample.sh script and the ones used on the configuration file.

If you are planning to run CASCABEL for a single library analysis, you can provide the complete path for the raw reads and the barcode metadata file directly on the configuration file (recomended), instead of using the init_sample.sh script:

```yaml
#------------------------------------------------------------------------------#
#                             INPUT FILES                                      #
#------------------------------------------------------------------------------#
# Here you have to enter FULL PATH! to the raw reads and to the metadata file  #
# fw_reads:  Full path to raw reads in forward direction                       #
# rw_reads:  Full path to raw reads in reverse direction                       #
# metadata:  Full path to metadata with barcodes for library splitting         #
#------------------------------------------------------------------------------#
fw_reads: "/path/to/raw/data/fw_reads.fq" 
rv_reads: "/path/to/raw/data/rv_reads.fq" 
metadata: "/path/to/barcode/file.tsv"" 
```

Or you can also pass those arguments with the *--config* option within the command line. i.e:

`snakemake --configfile config.yaml --config RUN="MyRUN" fw_reads="/path/to/raw/data/fw_reads.fq" RV_reads="/path/to/raw/data/rv_reads.fq" metadata="/path/to/barcode/file.tsv"`

The RUN variable can be set here or remain empty, in the latter case, the user must assign this value via the command line. The “description” variable is designed to store information that is included on the final report, so you can use this variable if you want to have some specific description of your analysis on the final report.

```yaml
#------------------------------------------------------------------------------#
#                               RUN                                            #
#------------------------------------------------------------------------------#
# Name of the RUN - Only use alphanumeric characters and don't use spaces.     #
# This argument helps the user to execute different runs (pipeline execution)  #
# with the same input data but with different parameters (ideally).            #
# The RUN variable can be set here or remain empty, in the latter case, the    #
# user must assign this value via the command line --config RUN=User_run_name  #
#------------------------------------------------------------------------------#
RUN: "" 

#------------------------------------------------------------------------------#
#                           Description                                        #
#------------------------------------------------------------------------------#
# Brief description for the pipeline. Any description written here will be     #
# included on the final report. This field is not mandatory so it canremain    #
# empty                                                                        #
#------------------------------------------------------------------------------#
description: "" 
```