Pages:
[Setup Guide](wiki/How-to-setup-ngsane) 
[User Guide](wiki/How-to-use-ngsane)

# Advanced Production Informatics


### AIM: Reduce overhead of set-up and scripting for new projects
The first steps of analysing sequencing data (2GS,NGS) has entered a transitional period where on one hand most analysis steps can be automated and standardized (pipeline), while on the other constantly evolving protocols and software updates makes maintaining these analysis pipelines labour intensive.  
I propose a centralized system within CSIRO that is flexible to cater for different analyses while also being generic to efficiently disseminate labour intensive maintenance and extension amongst the user community. 


###Crowd-sourcing not Wheel-reinvention
Academic tools will remain the methods of choice for [cutting-edge data analysis](http://precedings.nature.com/documents/6107/version/1), however, most do not comply with even very basic software-development practice (i.e. poor documentation,  lack of legacy –support), which makes setting-up and maintenance time consuming. 
A similar issue applies to reference data sets, which need to be downloaded and often filtered and converted into a usable format.  
Summarizing quality control and data yield in a meaningful way remains a labour intensive expert task. 
Rather than individually battling these issues, a more efficient way would be to have a centralized system set up that is collectively maintained by the researchers who are using the system. 
Benefits would be:
* Sharing modular methods/scripts for data analysis and summary 
* Ensuring consistency and reproducibility by keeping scripts separate from data
* Benchmarking quality amongst other datasets within your organization
* Enabling collaborative knowledge gain
* Making developers’ expert knowledge available to users by enforcing scripts to have a self-contained quality control stage

![submit jobs](https://github.com/allPowerde/ngsane/raw/master/doc/images/overview.jpg) ![result](https://github.com/allPowerde/ngsane/raw/master/doc/images/projectCard.jpg)


## Detailed Steps

For detailed information see [Setup Guide](wiki/How-to-setup-ngsane) and [User Guide](wiki/How-to-use-ngsane).

* Prepare config.txt file to specify what needs to be done in a project
* Start Trigger Pipelines and the different advanced production informatics tasks. <pre> trigger.sh config.txt armed </pre>
* Generate Project Card <pre> trigger.sh config.txt html </pre>
* If rerun is necessary choose individual files to be rerun by 
<pre> trigger.sh config.txt keep
[delete all filenames in qout/<TASK>/runnow.txt that do not have to be rerun]
trigger.sh config.txt armed
</pre>
* Jobs can be run directly and not qsubmitted with (e.g. for testing)
<pre> trigger.sh config.txt direct </pre>

## Implemented capabilities

<table><tr>
<td>scripts <td> Flag <td> Task <td></tr><tr>
<td>fastQC.sh <td> RUNFASTQC <td> fastqc <td></tr><tr>
<td>bwa.sh <td> RUNMAPPINGBWA2 <td> mapping with BWA <td></tr><tr>
<td>tophatcuff.sh <td> RUNTOPHATCUFF2 <td> mapping with tophat and cufflinks <td> </tr><tr>
<td>bowtie2.sh <td> RUNMAPPINGBOWTIE2 <td> mapping with bowtie2 <td></tr><tr>
<td>rrbsmap.sh <td> RUNMAPPINGRRBS <td> mapping of rrbs reads (in progress)<td></tr><tr>
<td>reCalAln.sh <td> RUNREALRECAL2 <td> realignment and recalibration of bam files <td> </tr><tr>
<td>reCalAln2.sh <td> RUNREALRECAL3 <td> realignment and recalibration of bam files (gatk 2.5) <td> </tr><tr>
<td>annotateBam.sh  <td> RUNANNOTATINGBAM <td> Annotate bam file <td></tr><tr>
<td>gatkDOC.sh <td> DEPTHOFCOVERAGE2 <td> GATK depth of coverage analysis <td> </tr><tr>
<td>samSNPs.sh samSNPscollect <td> RUNSAMVAR <td> Variant calling with samtools <td> </tr><tr>
<td>gatkSNPs.sh <td> RUNVARCALLS <td>  Variant calling with GATK <td></tr><tr>
<td>gatkSNPs2.sh <td> RUNVARCALLS3 <td>  Variant calling with GATK (gatk 2.5) <td></tr><tr>
<td>annovar.sh <td> RUNANNOTATION <td> Annotate Variants with annovar <td></tr><tr>
<td>customplex.sh <td> RUNCUSTOMPLEX <td> custom multiplex <td></tr><tr>
<td>header.sh <td> <td> Header file with modules/paths to programs<td></tr><tr>
<td>pbsTemp.sh <td> <td> submission template <td></tr><tr>
<td>QC.sh <td> <td> quality control template <td></tr><tr>
<td>makeSummary.sh <td>  <td> summary <td></tr><tr>
<td>trigger.sh <td>  <td> submission script <td></tr><tr>
<td>downsample.sh <td> RUNDOWNSAMPLING <td> Downsample to have even coverage <td>
</tr>
</table>

