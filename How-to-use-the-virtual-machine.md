![CSIRO](https://github.com/BauerLab/ngsane/raw/master/doc/images/Logo-CSIRO.png)
![Garvan](https://github.com/BauerLab/ngsane/raw/master/doc/images/Logo-Garvan.png)

**Note: currently available AMI-image (up to NGSANE v0.5.0.1): ami-75721c4f**

Processing genomic information at scale remains challenging due the large investment associated with compute hardware and IT personnel, which is a barrier to entry for small laboratories and difficult to maintain at peak times for larger institutes. This hampers the creation of time-reliable production informatics environments for clinical genomics. Commercial cloud computing frameworks, like Amazon Web Services (AWS) provide an economical alternative to in-house compute clusters as they allow outsourcing of computation to third-party providers, while retaining the software and compute flexibility. To cater for this resource-hungry, fast pace yet sensitive environment of personalized medicine we have created an Amazon Machine Image (AMI) for NGSANE.

A virtual machine is a great way for you to get started with NGSANE without having to install large numbers of third-party programs yourself. We have created a virtual machine image with NGSANE as well as all the currently implemented NGS analysis programs (see [[How-to-setup-ngsane]])

* Option 1: Run image on VirtualBox on your desktop (free, no job scheduling, i.e. direct-mode only)
* Option 2: Run image on a Virtual Cloud at Amazon EC2 (charge, full capabilities)


![Ami to E2C](https://raw.github.com/BauerLab/ngsane/master/doc/images/EC2_Ami.jpg) 

**Fig. 1** Overview of how the NGSANE AMI stored at Amazon can be deployed to a virtual cluster via MIT's starcluster framework 

### Option 1: Run image on VirtualBox locally

This will allow to you test NGSANE free of charge. Since you will running the image locally rather than on a hpc-cluster you can run NGSANE jobs only sequentially in 'direct'-mode. 

Steps:
* Download and install [VirtualBox](https://www.virtualbox.org/)
* Export the EC2 [image]() as Virtual Machine image [see instructions](http://aws.amazon.com/ec2/vmimport/) 
* Import to VirtualBox
* Spin up image

### Option 2: Run image on a Virtual Cloud at Amazon EC2

This option will enable you to test NGSANE's full functionality (direct as well as qsub). You have to have an Amazon AWS account and you may be charged for AWS usage. While you can test NGSANE on the toy data, you also have everything at your disposal to run NGSANE on your real data. 

Steps 
1. Install MIT's [starcluster](http://star.mit.edu/cluster/)
`easy_install StarCluster`
or
`pip install StarCluster` 

2. Setup your ~/.starcluster/config as described in the [tutorial](http://star.mit.edu/cluster/docs/latest/quickstart.html) 

3. You need to change the region as our image is currently located in Sydney (or you transfer it to your location).
```
AWS_REGION_NAME = ap-southeast-2
AWS_REGION_HOST = ec2.ap-southeast-2.amazonaws.com
```

4. Specify the [ami image]() and the node-type (for real production you will have to pick a [larger node](http://aws.amazon.com/ec2/instance-types/))
```
NODE_IMAGE_ID = ami-75721c4f
NODE_INSTANCE_TYPE =  t1.micro
```

5. Specify how many nodes you want to spin up (again for real production you need more)
```
CLUSTER_SIZE = 2
```

6. start the cluster, which takes ~5min, and once started login and switch to the sgeadmin user
<pre><code>-bash-4.1$ starcluster start mycluster
-bash-4.1$ starcluster sshmaster mycluster
-bash-4.1$ su - sgeadmin
</pre></code>
alternatively, since ti.micro is too small even for the toydata (JAVA's VM run with so little memory), you can start a [larger instance](http://aws.amazon.com/ec2/instance-types/) e.g. 

| Instance_Family | Instance_Type | Processor_Arch | vCPU | ECU  | Memory (GiB) | Price in AUD^ |
| ------------- |:-------------:| -----:| ------------- |:-------------:| -----:|  -----:|
| General purpose | m1.large | 64-bit | 2 | 4 | 7.5  | 0.320 per Hour |
| Memory optimized | m2.xlarge | 64-bit | 2 | 6.5 | 17.1 | 0.495 per Hour|
| General purpose  | m1.xlarge | 64-bit | 4 | 8 | 15  | 0.640 per Hour |
^ see Amazon pricing for current rates

However, you do not have to accept these prices but bit on a shot-instance (idol threads). First find out how much a spot instance currently cost, double the average cost to avoid drop-out when spot-prices peak and then create the cluster, (Note, the master node is launched as an on-demand instance by default for stability)
<pre><code>-bash-4.1$ starcluster spothistory -p m2.xlarge
StarCluster - (http://star.mit.edu/cluster) (v. 0.94.2)
Software Tools for Academics and Researchers (STAR)
Please submit bug reports to starcluster@mit.edu
\>\>\> Current price: $0.0590
\>\>\> Max price: $1.0000
\>\>\> Average price: $0.2586
-bash-4.1$ starcluster start -b 0.40 -i m2.xlarge myspotcluster
-bash-4.1$ starcluster sshmaster myspotcluster
root@master:~# su - sgeadmin
</pre></code>

## Use the cluster 

7. Test the cluster
Write a test script, like so
<pre>
#!/bin/bash
#$ -N blast
#$ -j y
#$ -cwd

echo ">>>>> test "
echo ">>>>> startdate "`date`
echo ">>>>> hostname "`hostname`
echo ">>>>> job_name "$JOB_NAME
echo ">>>>> job_id "$JOB_ID
echo ">>>>> array ID ${SGE_TASK_ID}"
echo ">>>>> $(which trigger.sh)"
</pre>

And run it
<pre><code>sgeadmin@master:~$ module load ngsane
sgeadmin@master:~$ qsub -V -t 1-4 test.qsub
</pre></code>
You should receive 4 `blast.*` output files, which should have both master and node001 as hostname and all should be able to print out the NGSANE path. 

8. You now can start using NGSANE as described on the [usage-page](How-to-use-ngsane). E.g. try running NGSANE's smokebox (as [explained](How-to-setup-ngsane#test-ngsane-by-running-the-smokebox)), which already contains toy-data and the toy-reference-set
<pre><code>sgeadmin@master:~$  module load ngsane
sgeadmin@master:~$  cd /home/sgeadmin/smokebox
sgeadmin@master:~$  make
</pre></code>

9. Once done all jobs have finished (check with `qstat`; ca. 20 min) run test
<pre><code>sgeadmin@master:~$  make test
PASS result/diffCHIPSEQ.txt
PASS result/diffTOPHATCUFFHTSEQ.txt
PASS result/diffVARCALLS.txt
</pre></code>
You can view the created result file with a text based browser `lynx result/SummaryCHIPSEQ.html` (web service coming soon).

10. Leave sgeadmin, leave the cluster and terminate the cluster so you are not charged anymore
<pre><code>sgeadmin@master:~$ exit
root@master:~# exit
-bash-4.1$ starcluster terminate mycluster
</pre></code>

## Make changes to the image

To make changes to the image (e.g. install new programs) you just have to start a one-node instance of the AMI
```
starcluster start -o -s 1 -i t1.micro -n <AMI-image-id> imagehost
starcluster sshmaster imagehost
```
please note that for some programs t1.micro has insufficient memory.

Once the changes to the image have been applied save the new image from the [Amazon Web Service Console](https://console.aws.amazon.com). Be patient as creating an image takes some time. Afterwards don't forget to terminate your cluster again:
```
starcluster terminate imagehost
```
