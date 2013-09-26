Processing NGS data with NGSANE takes only a couple of simple steps assuming the framework has been [set up](wiki/How-to-setup-ngsane) properly.

### Create a project 

1. Create a folder for your project (Sandbox_ngd1 in this example)
<pre><code>-bash-4.1$ mkdir Sandbox_ngd1
cd Sandbox_ngd1</code></pre>
2. Create a folder for the raw fastq data. This folder must be named _fastq_ 
<pre><code>-bash-4.1$ mkdir fastq && cd fastq</code></pre>

### Place the raw data into fastq folder

1. Within fastq folder create a set of folder that capture some meaningful description about the sequencing libraries e.g. _cancer_ and _normal_. Add as many as required. In the example below I create a folder called Region
<pre><code>-bash-4.1$ mkdir Region</code></pre>
2. Place the sequence libraries into the corresponding folders. Alternatively make a link. Rinse and repeat for other libraries and/or read 2 files. You can place multiple libraries into any one condition folder, e.g. replicates. 
For example, there are two sequencing libraries in the example fastq/Region folder (test and test2) both with their read pairs (i.e. R1 and R2):
<pre><code>-bash-4.1$ ls fastq/Region
test2_R1.fastq.gz  test2_R2.fastq.gz  test_R1.fastq.gz  test_R2.fastq.gz
</code></pre>
3. return to the project folder 

### Customise the config file(s) for the pipelines of interest

1. get the sampleConfig files from the folder NGSANE has been installed 
<pre><code>-bash-4.1$ cp $NGSANE_BASE/sampleConfigs/bowtie_config.txt .</code></pre>
2. Adjust the config file as of the comments within the file. In the example I will run bowtie on the two paired libraries in the Region folder. Also the read identifiers and fastq suffix is adjusted accordingly.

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

# which files to run on (replace sample with folders within fastq firectory)
declare -a DIR; DIR=( Region )

# where to write the output
OUT=$SOURCE

# where to write the log files
QOUT=$OUT/qout

# read indicator
READONE="_R1"
READTWO="_R2"

# fastq file suffix
FASTQ="fastq.gz"

# reference genome
FASTA=/share/ClusterShare/biodata/contrib/genomeIndices_garvan/iGenomes/Homo_sapiens/UCSC/hg19/Sequence/BowtieIndex/genome.fa

# chromosome sizes
GENOME_CHROMSIZES=/share/ClusterShare/biodata/contrib/genomeIndices_garvan/iGenomes/Homo_sapiens/UCSC/hg19/Sequence/WholeGenomeFasta/genome.chrom.sizes

#********************
# PARAMETER (mandatory)
#********************
EXPID="Celltype"
LIBRARY="ChIPseq"
PLATFORM="Illumina"

# additional bowtie parameters
BOWTIEADDPARAM="-v 3 -m 1 --tryhard --best --strata --time"

# Fragment length to extend reads downstream  - only relevant for single-end
# libraries during bigwig generation
# Fragment length of -1 will use the genomic fragment covered by the
# read-mates if the input is a paired read library
FRAGMENTLENGTH=-1
</code></pre>

## How to submit a job using NGSANE

1. To execute a job go to your project directory (e.g. Sandbox_ngd1)
<pre><code>-bash-4.1$ cd ~/research/Sandbox_ngd1/</code></pre>
2. Load the NGSANE module (in case it is installed as a module)
<pre><code>-bash-4.1$ module load gi/ngsane/0.1.0.1</code></pre>
3. test the configuration (e.g. bowtie_config.txt) using the trigger. This should provide an overview of the jobs that will be submitted to the cluster.
<pre><code>-bash-4.1$ trigger.sh ./bowtie_config.txt</code></pre>
This produces the following response:
<pre><code>Region
********* bowtie
>>>>> setup environment
>>>>>Region/test2
/share/ClusterShare/software/contrib/fabbus/ngsane/master/mods/bowtie.sh -k /home/fabbus/research/Sandbox_ngd1/bowtie_config.txt -t 16 -m 59 -f /home/fabbus/research/Sandbox_ngd1/fastq/Region/test2_R1.fastq.gz -r /share/ClusterShare/biodata/contrib/genomeIndices_garvan/iGenomes/Homo_sapiens/UCSC/hg19/Sequence/BowtieIndex/genome.fa -o /home/fabbus/research/Sandbox_ngd1/Region/bowtie --rgid Celltype --rglb ChIPseq --rgpl Illumina --rgsi Region --fastqName fastq.gz -R
>>>>>Region/test
/share/ClusterShare/software/contrib/fabbus/ngsane/master/mods/bowtie.sh -k /home/fabbus/research/Sandbox_ngd1/bowtie_config.txt -t 16 -m 59 -f /home/fabbus/research/Sandbox_ngd1/fastq/Region/test_R1.fastq.gz -r /share/ClusterShare/biodata/contrib/genomeIndices_garvan/iGenomes/Homo_sapiens/UCSC/hg19/Sequence/BowtieIndex/genome.fa -o /home/fabbus/research/Sandbox_ngd1/Region/bowtie --rgid Celltype --rglb ChIPseq --rgpl Illumina --rgsi Region --fastqName fastq.gz -R
</code></pre>
4. If happy, submit the job by running the trigger in armed mode and follow the prompt.
<pre><code>-bash-4.1$ trigger.sh ./bowtie_config.txt armed
>>>>>>>>>> armed
Double check! Then type 'safetyoff' and hit enter to launch the job: safetyoff
... take cover!
</code></pre>
which produces the following response:
<code><pre>
Region
********* bowtie
>>>>> setup environment
>>>>>Region/test2
/share/ClusterShare/software/contrib/fabbus/ngsane/master/mods/bowtie.sh -k /home/fabbus/research/Sandbox_ngd1/bowtie_config.txt -t 16 -m 59 -f /home/fabbus/research/Sandbox_ngd1/fastq/Region/test2_R1.fastq.gz -r /share/ClusterShare/biodata/contrib/genomeIndices_garvan/iGenomes/Homo_sapiens/UCSC/hg19/Sequence/BowtieIndex/genome.fa -o /home/fabbus/research/Sandbox_ngd1/Region/bowtie --rgid Celltype --rglb ChIPseq --rgpl Illumina --rgsi Region --fastqName fastq.gz -R
armed
Jobnumber 177435
>>>>>Region/test
/share/ClusterShare/software/contrib/fabbus/ngsane/master/mods/bowtie.sh -k /home/fabbus/research/Sandbox_ngd1/bowtie_config.txt -t 16 -m 59 -f /home/fabbus/research/Sandbox_ngd1/fastq/Region/test_R1.fastq.gz -r /share/ClusterShare/biodata/contrib/genomeIndices_garvan/iGenomes/Homo_sapiens/UCSC/hg19/Sequence/BowtieIndex/genome.fa -o /home/fabbus/research/Sandbox_ngd1/Region/bowtie --rgid Celltype --rglb ChIPseq --rgpl Illumina --rgsi Region --fastqName fastq.gz -R
armed
Jobnumber 177436
</code></pre>

## Generate Project Card

Once the job finished you can create a summary html file by executing the trigger with the html parameter
<pre><code>-bash-4.1$ trigger.sh ./bowtie_config.txt html
>>>>>>>>>> html
run
QC
gather dirs</code></pre>
The Summary.html file will be available from the project folder.
