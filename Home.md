Pages:
* [Setup Guide](wiki/How-to-setup-ngsane) 
* [User Guide](wiki/How-to-use-ngsane)
  * [NGSANE's Virtual Machine](wiki/How-to-use-the-virtual-machine)
  * [HPC Customization](wiki/HPC-Customization)
* [Developer Guide](wiki/How-to-make-a-mod)
* [Quick Tips](https://github.com/BauerLab/ngsane/wiki/QuickTips)

# Advanced Production Informatics

### AIM: Reduce overhead of set-up and scripting for new projects
The first steps of analysing sequencing data (2GS,NGS) has entered a transitional period where on one hand most analysis steps can be automated and standardized (pipeline), while on the other constantly evolving protocols and software updates makes maintaining these analysis pipelines labour intensive.  
NGSANE offers a highly flexible framework to cater for different analyses types on high-performance-compute (HPC) systems while also being generic enough to efficiently disseminate labour intensive maintenance and extension amongst the user community. 

###Crowd-sourcing not Wheel-reinvention
Academic tools will remain the methods of choice for [cutting-edge data analysis](http://precedings.nature.com/documents/6107/version/1), however, most do not comply with even very basic software-development practice (i.e. poor documentation,  lack of legacy –support), which makes setting-up and maintenance time consuming. 
A similar issue applies to reference data sets, which need to be downloaded and often filtered and converted into a usable format.  
Summarizing quality control and data yield in a meaningful way remains a labour intensive expert task. 
Rather than individually battling these issues, a more efficient way would be to have a centralized system set up that is collectively maintained by the researchers who are using the system. 
Benefits would be:
* Sharing modular methods/scripts for data analysis and summary
* Optimized task-packaging for efficient HPC resource utilization
* Ensuring consistency and reproducibility by keeping scripts separate from data
* Benchmarking quality amongst other datasets within your organization
* Enabling collaborative knowledge gain
* Making developers’ expert knowledge available to users by enforcing scripts to have a self-contained quality control stage

![submit jobs](https://github.com/allPowerde/ngsane/raw/master/doc/images/overview.jpg) 

**Fig.1**: Overview over NGSANE's functionality and structure. Each project (Input) has a project specific config file (**A**) holding the necessary customizations for the planned analysis tasks. Note, each project can have multiple config files for each analysis task. Distinct from the project is the NGSANE core, which contains the pan-project configuration file (header.sh **B**), defining program paths and system settings. Also in the core is the script that executes the analysis tasks (trigger.sh **C**) by submitting qsub-jobs to the HPC (red). The actual analysis scripts are located in /mods (green), which can be per-defined tasks, custom-user tasks, or pipeline-combos. After execution, the Output contains result files as well as a project-card (**E**) summarizing the program calls and results.


![result](https://github.com/allPowerde/ngsane/raw/master/doc/images/projectCard.jpg)

**Fig.2**: The figure shows NGSANE's project card (Fig.1 **E**). 

## Quickstart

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
