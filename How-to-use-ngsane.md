Processing NGS data with NGSANE takes only a couple of simple steps assuming the framework has been [set up](How-to-setup-ngsane) properly or you are working from our [Virtual Machine image](How-to-use-the-virtual-machine). Please also see the smokebox for a [ready-to-test-setup](How-to-setup-ngsane#test-ngsane-by-running-the-smokebox) of all analysis currently supported, however, note that every module is self-encapsulated and only needs the programs defined by the `MODULE_<TASK>` as defined in the [sample_header.sh](../blob/master/conf/sample_header.sh).


![submit jobs](https://github.com/allPowerde/ngsane/raw/master/doc/images/overview.jpg) 

**Fig.1**: Overview over NGSANE's functionality and structure. Each project (Input) has a project specific config file (**A**) holding the necessary customizations for the planned analysis tasks. Note, each project can have multiple config files for each analysis task. Distinct from the project is the NGSANE core, which contains the pan-project configuration file (header.sh **B**), defining program paths and system settings. Also in the core is the script that executes the analysis tasks (trigger.sh **C**) by submitting qsub-jobs to the HPC (red). The actual analysis scripts are located in /mods (green), which can be per-defined tasks, custom-user tasks, or pipeline-combos. After execution, the Output contains result files as well as a project-card (**E**) summarizing the program calls and results.


### Create a project 

1. Create a folder for your project (test_project in this example)
<pre><code>-bash-4.1$ mkdir test_project/
cd test_project/</code></pre>
2. Create a folder for the raw fastq data. This folder must be named _fastq_ 
<pre><code>-bash-4.1$ mkdir fastq && cd fastq</code></pre>

### Place the raw data into fastq folder

1. Within fastq folder create a set of folder that capture some meaningful description about the sequencing libraries e.g. _cancer_ and _normal_. Add as many as required. In the example below I create a folder called Region
<pre><code>-bash-4.1$ mkdir Brain</code></pre>
2. Place the sequence libraries into the corresponding folders. Alternatively make a link. Rinse and repeat for other libraries and/or read 2 files. You can place multiple libraries into any one condition folder, e.g. replicates. 
For example, there are two sequencing libraries in the example fastq/Brain folder (test and test2) both with their read pairs if available (i.e. R1 and R2):
<pre><code>-bash-4.1$ ls Brain/
CTCF_chr16_R1.fq.gz  Input_chr16_R1.fq.gz
</code></pre>
3. return to the project folder 
<pre><code>-bash-4.1$ cd ..</code></pre>

The folder structure would now look like this:
<pre><code>-bash-4.1$ tree  .
.
├── fastq
│   └── Brain
│       ├── CTCF_chr16_R1.fq.gz
│       └── Input_chr16_R1.fq.gz
</code></pre>

### Customise the config file(s) for the pipelines of interest

1. create a folder for the configuration files and change directory
<pre><code>-bash-4.1$ mkdir configs
cd configs
</code></pre>
2. get the sampleConfig files from the folder NGSANE has been installed (you may want to define an environment variable like NGSANE_BASE if not already present in your system).
<pre><code>-bash-4.1$ cp $NGSANE_BASE/sampleConfigs/bowtie_config.txt .</code></pre>
3. Adjust the config file as of the comments within the file. In the example I run bowtie on the two libraries in the _Brain_ folder. Also the read identifiers and fastq suffix is adjusted accordingly.

<pre><code>#####################################
# Resources
#####################################

#********************
# Tasks
#********************
RUNMAPPINGBOWTIE="1"    # mapping with bowtie

#********************
# Paths
#********************

SOURCE=$(pwd)

# which folder to run on (i.e. folders within fastq directory)
declare -a DIR; DIR=( Brain )

# folder/task containing the data this task operates on
INPUT_BOWTIE="fastq"

# where to write the output
OUT=$SOURCE

# where to write the log files
QOUT=$OUT/qout

#********************
# PARAMETER (mandatory)
#********************

# fastq file suffix
FASTQ="fq.gz"

# read indicator immediately preceding the fastq file suffix
READONE="_R1"
READTWO=

# reference genome, 
FASTA=/share/ClusterShare/biodata/contrib/genomeIndices_garvan/iGenomes/Homo_sapiens/UCSC/hg19/Sequence/BowtieIndex/genome.fa

# library tags
EXPID="Brain"
LIBRARY="ChIPseq"
PLATFORM="Illumina"

#********************
# PARAMETER (optional overwriting defaults)
#********************

# FASTQ encoding (Phred score), leave empty to detect automatically
FASTQ_PHRED=

# additional bowtie parameters
BOWTIEADDPARAM="-v 3 -m 1 --tryhard --best --strata --time"
</code></pre>

The folder structure would now look like this:
<pre><code>-bash-4.1$ tree  .
.
├── configs
│   └── bowtie_config.txt
├── fastq
│   └── Brain
│       ├── CTCF_chr16_R1.fq.gz
│       └── Input_chr16_R1.fq.gz
</code></pre>

## How to submit a job using NGSANE

1. To execute a job go to your project directory (e.g. test_project)
<pre><code>-bash-4.1$ cd ~/test_project/</code></pre>
2. Load the NGSANE module (in case it is installed as a module)
<pre><code>-bash-4.1$ module load gi/ngsane/0.2.0</code></pre>
3. test the configuration (e.g. bowtie_config.txt) using the trigger. This should provide an overview of the jobs that will be submitted to the cluster.
<pre><code>-bash-4.1$ trigger.sh configs/bowtie_config.txt</code></pre>
This produces the following response:
<pre><code>[NGSANE] Trigger mode: [empty] (dry run)
[NOTE] Folders: Brain
[Task] bowtie
[NOTE] setup enviroment
[TODO] Brain/CTCF_chr16_R1.fq.gz
[TODO] Brain/Input_chr16_R1.fq.gz
[NOTE] proceeding with job scheduling...
[NOTE] Brain/CTCF_chr16
[NOTE] make Brain/bowtie/CTCF_chr16.asd.bam.dummy
[ JOB]  /share/ClusterShare/software/contrib/gi/ngsane/0.2.0/mods/bowtie.sh -k /home/fabbus/test_project/configs/bowtie_config.txt -f /home/fabbus/test_project/fastq/Brain/CTCF_chr16_R1.fq.gz -o /home/fabbus/test_project/Brain/bowtie --rgsi Brain
[NOTE] Brain/Input_chr16
[NOTE] make Brain/bowtie/Input_chr16.asd.bam.dummy
[ JOB]  /share/ClusterShare/software/contrib/gi/ngsane/0.2.0/mods/bowtie.sh -k /home/fabbus/test_project/configs/bowtie_config.txt -f /home/fabbus/test_project/fastq/Brain/Input_chr16_R1.fq.gz -o /home/fabbus/test_project/Brain/bowtie --rgsi Brain
</code></pre>
4. If happy, submit the job by running the trigger in armed mode and follow the prompt.
<pre><code>-bash-4.1$ trigger.sh configs/bowtie_config.txt armed
[NGSANE] Trigger mode: armed
Double check! Then type safetyoff and hit enter to launch the job: safetyoff
... take cover!
</code></pre>
which produces the following response:
<code><pre>[NOTE] Folders: Brain
[Task] bowtie
[NOTE] setup enviroment
[TODO] Brain/CTCF_chr16_R1.fq.gz
[TODO] Brain/Input_chr16_R1.fq.gz
[NOTE] proceeding with job scheduling...
[NOTE] Brain/CTCF_chr16
[NOTE] make Brain/bowtie/CTCF_chr16.asd.bam.dummy
[ JOB]  /share/ClusterShare/software/contrib/gi/ngsane/0.2.0/mods/bowtie.sh -k /home/fabbus/test_project/configs/bowtie_config.txt -f /home/fabbus/test_project/fastq/Brain/CTCF_chr16_R1.fq.gz -o /home/fabbus/test_project/Brain/bowtie --rgsi Brain
Jobnumber 290243
[NOTE] Brain/Input_chr16
[NOTE] make Brain/bowtie/Input_chr16.asd.bam.dummy
[ JOB]  /share/ClusterShare/software/contrib/gi/ngsane/0.2.0/mods/bowtie.sh -k /home/fabbus/test_project/configs/bowtie_config.txt -f /home/fabbus/test_project/fastq/Brain/Input_chr16_R1.fq.gz -o /home/fabbus/test_project/Brain/bowtie --rgsi Brain
Jobnumber 290244
</code></pre>
Note, you can run NGSANE two other modes than `armed`: `debug` and `direct`. **Debug** will execute the analysis task (here bowtie.sh) directly on the headnode instead of submitting it as a job and will write the output direct to stdout (the screen) -- this is recommended if you just want to know whether the tasks run in principle. **Direct** also will execute the scripts on the headnode but will direct the output to the logfiles (as also done by qsub) -- this is generally not recommended unless you do not have access to a hpc-cluster.  

5. Once the calculation finished the project will contain a folder called _Brain_ with the results, especially the *a*ligned, *s*orted and *d*uplicate marked bam files. Log files are placed in qout.
<pre><code>-bash-4.1$ ├── Brain
│   └── bowtie
│       ├── CTCF_chr16.asd.bam
│       ├── CTCF_chr16.asd.bam.bai
│       ├── CTCF_chr16.asd.bam.cov.tdf
│       ├── CTCF_chr16.asd.bam.html
│       ├── CTCF_chr16.asd.bam.stats
│       ├── Input_chr16.asd.bam
│       ├── Input_chr16.asd.bam.bai
│       ├── Input_chr16.asd.bam.cov.tdf
│       ├── Input_chr16.asd.bam.html
│       ├── Input_chr16.asd.bam.stats
│       └── metrices
│           ├── CTCF_chr16.asd.bam.alignment_summary_metrics
│           ├── CTCF_chr16.asd.bam.dupl
│           ├── CTCF_chr16.asd.bam.quality_by_cycle.jpg
│           ├── CTCF_chr16.asd.bam.quality_by_cycle_metrics
│           ├── CTCF_chr16.asd.bam.quality_by_cycle.pdf
│           ├── CTCF_chr16.asd.bam.quality_distribution.jpg
│           ├── CTCF_chr16.asd.bam.quality_distribution_metrics
│           ├── CTCF_chr16.asd.bam.quality_distribution.pdf
│           ├── Input_chr16.asd.bam.alignment_summary_metrics
│           ├── Input_chr16.asd.bam.dupl
│           ├── Input_chr16.asd.bam.quality_by_cycle.jpg
│           ├── Input_chr16.asd.bam.quality_by_cycle_metrics
│           ├── Input_chr16.asd.bam.quality_by_cycle.pdf
│           ├── Input_chr16.asd.bam.quality_distribution.jpg
│           ├── Input_chr16.asd.bam.quality_distribution_metrics
│           └── Input_chr16.asd.bam.quality_distribution.pdf
├── configs
│   └── bowtie_config.txt
├── fastq
│   └── Brain
│       ├── CTCF_chr16_R1.fq.gz
│       └── Input_chr16_R1.fq.gz
├── igv.log
├── qout
│   └── bowtie
│       ├── Brain_CTCF_chr16.out
│       ├── Brain_Input_chr16.out
│       └── job.20131023.log
└── tmp
</code></pre>
## Generate Project Card

Once the job finished you can create a summary html file by executing the trigger with the html parameter
<pre><code>-bash-4.1$ trigger.sh configs/bowtie_config.txt report
[NGSANE] Trigger mode: report
>>>>> Generate HTML report
>>>>> startdate Wed Oct 23 11:18:08 EST 2013
>>>>> hostname gamma01.local
>>>>> makeSummary.sh -k /home/fabbus/test_project/configs/bowtie_config.txt
--R           --
 R version 3.0.0 (2013-04-03) -- "Masked Marvel" Copyright (C) 2013 The R Foundation for Statistical Computing Platform: x86_64-unknown-linux-gnu (64-bit)
--Python      --
 Python 2.7.3
QC - bowtie
>>>>> Generate HTML report - FINISHED
>>>>> enddate Wed Oct 23 11:18:09 EST 2013
</code></pre>
The Summary.html file will be available from the project folder.
<pre><code>-bash-4.1$ tree .
.
├── Brain
│   └── bowtie
│       ├── CTCF_chr16.asd.bam
│       ├── CTCF_chr16.asd.bam.bai
│       ├── CTCF_chr16.asd.bam.cov.tdf
│       ├── CTCF_chr16.asd.bam.html
│       ├── CTCF_chr16.asd.bam.stats
│       ├── Input_chr16.asd.bam
│       ├── Input_chr16.asd.bam.bai
│       ├── Input_chr16.asd.bam.cov.tdf
│       ├── Input_chr16.asd.bam.html
│       ├── Input_chr16.asd.bam.stats
│       └── metrices
│           ├── CTCF_chr16.asd.bam.alignment_summary_metrics
│           ├── CTCF_chr16.asd.bam.dupl
│           ├── CTCF_chr16.asd.bam.quality_by_cycle.jpg
│           ├── CTCF_chr16.asd.bam.quality_by_cycle_metrics
│           ├── CTCF_chr16.asd.bam.quality_by_cycle.pdf
│           ├── CTCF_chr16.asd.bam.quality_distribution.jpg
│           ├── CTCF_chr16.asd.bam.quality_distribution_metrics
│           ├── CTCF_chr16.asd.bam.quality_distribution.pdf
│           ├── Input_chr16.asd.bam.alignment_summary_metrics
│           ├── Input_chr16.asd.bam.dupl
│           ├── Input_chr16.asd.bam.quality_by_cycle.jpg
│           ├── Input_chr16.asd.bam.quality_by_cycle_metrics
│           ├── Input_chr16.asd.bam.quality_by_cycle.pdf
│           ├── Input_chr16.asd.bam.quality_distribution.jpg
│           ├── Input_chr16.asd.bam.quality_distribution_metrics
│           └── Input_chr16.asd.bam.quality_distribution.pdf
├── configs
│   └── bowtie_config.txt
├── fastq
│   └── Brain
│       ├── CTCF_chr16_R1.fq.gz
│       └── Input_chr16_R1.fq.gz
├── igv.log
├── qout
│   └── bowtie
│       ├── Brain_CTCF_chr16.out
│       ├── Brain_Input_chr16.out
│       └── job.20131023.log
├── Summary.html
└── tmp
</code></pre>

Live project cards can be viewed here:

* [SummaryCHIPSEQ.html](http://www.hpsc.csiro.au/users/bau04c/datahome/Sandbox/smokebox_ngsane/smokebox/result/SummaryCHIPSEQ.html)
* [SummaryVARCALLS.html](http://www.hpsc.csiro.au/users/bau04c/datahome/Sandbox/smokebox_ngsane/smokebox/result/SummaryVARCALLS.html)
* [SummaryTOPHATCUFFHTSEQ.html](http://www.hpsc.csiro.au/users/bau04c/datahome/Sandbox/smokebox_ngsane/smokebox/result/SummaryTOPHATCUFFHTSEQ.html)
