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