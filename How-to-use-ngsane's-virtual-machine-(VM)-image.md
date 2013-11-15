A virtual machine is a great way for you to get started with NGSANE without having to install large numbers of third-party programs yourself. We have created a virtual machine image with NGSANE as well as all the currently implemented NGS analysis programs (see [[How-to-setup-ngsane]])

* Option 1: Run image on VirtualBox on your desktop (free,direct-only)
* Option 2: Run image at Amazon (charge, direct-only)
* Option 3: Run image on a Virtual Cloud (charge, full)

### Option 1: Run image on VirtualBox locally

This will be the cheapest option (free) to test NGSANE. Since you will running the image locally rather than on a hpc-cluster you can run NGSANE jobs only sequentially in 'direct'-mode. 

Steps:
* Download [VirtualBox](https://www.virtualbox.org/)
* Export the EC2 [image]() as Virtual Machine image [see instructions](http://aws.amazon.com/ec2/vmimport/) 
* Import to VirtualBox
* Spin up image

### Option 2: Run image at Amazon

Running the image in the cloud will only give you access to NGSANE 'direct' functionality, like option 1, but here you do not have to download the image or install VirtualBox. You have to have an amazon account and you may be charged for AWS usage. 

### Option 3: Run image on a Virtual Cloud

This option will enable you to test NGSANE's full functionality (direct as well as qsub). You have to have an amazon account and you may be charged for AWS usage. While you can test NGSANE on the toy data, you also have everything at your disposal to run NGSANE on your real data. 

Steps 
* Install MIT's [starcluster](http://star.mit.edu/cluster/)
`easy_install StarCluster`
or
`pip install StarCluster` 
* Setup your ~/.starcluster/config as described in the [tutorial](http://star.mit.edu/cluster/docs/latest/quickstart.html) 
* You need to change the region as our image is currently located in Sydney (or you transfer it to your location).
```
AWS_REGION_NAME = ap-southeast-2
AWS_REGION_HOST = ec2.ap-southeast-2.amazonaws.com
```
* Specify the image [ami-a90a9693]() and the node-type (for real production you might want to go to a [larger node](http://aws.amazon.com/ec2/instance-types/))
```
NODE_IMAGE_ID = ami-a90a9693
NODE_INSTANCE_TYPE =  t1.micro
```
* Specify how many nodes you want to spin up (again for real production you need more)
```
CLUSTER_SIZE = 2
```
* start the cluster and once started login
```
 starcluster start mycluster
 starcluster sshmaster mycluster
```
* You now can start using NGSANE as described on the [usage-page](How-to-use-ngsane). E.g. try running NGSANE's smokebox (as [explained](How-to-setup-ngsane#test-ngsane-by-running-the-smokebox)), which already contains toy-data and the toy-reference-set
```
module load ngsane
cd /packages/ngsane/0.2.0_p2/smokebox
make
```
* terminate the cluster so you are not charged anymore
```
starcluster terminate mycluster
```

