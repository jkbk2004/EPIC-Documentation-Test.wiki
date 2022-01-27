.. _epic-wiki:

=================================
AUS Cross-Platform Build and Test
=================================

HPC-stack is a repository that provides a unified, shell script-based build system for building the software stack needed for the Unified Forecasting System (UFS) and applications. HPC-stack is part of the NCEPLIBS project and was written for the Joint Effort for Data assimilation Integration (JEDI) framework.

How is the HPC-stack built?
---------------------------

To build the HPC-stack, all you would need is to have some prerequisites installed and to follow three steps.

The prerequisites for building the HPC-stack are as follows: Lmod, CMake, make, wget, curl, and git.

Building the HPC-stack

*  Configure the build

   * In this step, choose the compiler, mpi, and python you would like to use, which is done by editing the config/config_custom.sh file.
     
     .. list-table:: Title
	:widths: 25 25 25 25 25 25 25 25 25
	:header-rows: 1
		      
   * - Apps
     - Orion
     - Cheyenne
     - AWS
     - GC
     - Azure
     - Ubuntu
     - MacOS
     - Redline cluster 
   * - non-container
     -
     - 
     -
     - 
     -
     - 
     -
     - 
   * - hpc-stack
     - intel
     - 
     - gnu-9.3
     - 
     -
     - 
     -
     - 
   * - SRW
     - intel
     - 
     - gnu-9.3
     - 
     -
     - 
     -
     - 
   * - container
     -
     - 
     -
     - 
     -
     - 
     -
     - 
   * - SRW
     - intel
     - 
     - gnu-9.3
     - 
     -
     - 
     -
     - 

Containers
==========

Both the build_intel and build_ubuntu use the stack_custom.yaml to build the HPC-stack, while the build_macOS uses the stack_mac.yaml configuration. The packages that are installed for both of these yaml files can be found here: `hpc-stack_yaml_pkgs <https://docs.google.com/spreadsheets/d/122bCY4Mh9LlR8ePTHOYfMI7xZWUtZaDbPH2krA-9Fn0/edit?usp=sharing>`__

The HPC-stack uses the Intel ‘classic’ compilers (ifort, icc, icpc), which are equivalent to the new set of paid compilers. These Intel ‘classic’ compilers are still free and are a part of the Intel OneAPI name.

Actions:

prepared ubuntu20.04-epic container and followed up to add libtiff-dev package in it.
hpc-build steps (aws case):

singularity pull ubuntu20.04-epic.sif docker://noaaepic/ubuntu20.04-epic

singularity build --sandbox ubuntu20.04-epic ubuntu20.04-epic.sif

cd ubuntu20.04-epic and make contrib dir to mount /contrib to the container

cd ..

git clone -b feature/singularity https://github.com/noaa-emc/hpc-stack.git

cd ubuntu20.04-epic

singularity shell -e --writable --bind /contrib:/contrib ubuntu20.04-epic

cd hpc-stack

./setup_modules.sh -p /home/jong/hpc-stack/cloud/hpc-modules -c config/config_custom.sh

sed -i "10 a source /usr/share/lmod/6.6/init/bash" ./build_stack.sh

sed -i "10 a source /usr/share/lmod/lmod/init/bash" ./build_stack.sh

sed -i '10 a export PATH=/usr/local/sbin:/usr/local/bin:$PATH' ./build_stack.sh

sed -i '10 a export LD_LIBRARY_PATH=/usr/local/lib64:/usr/local/lib:$LD_LIBRARY_PATH' ./build_stack.sh

sed -i '10 a export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH' ./build_stack.sh

./build_stack.sh -p /home/jong/hpc-stack/cloud/hpc-modules -c config/config_custom.sh -y stack/stack_custom.yaml -m

Other technical tips:

Need to update but a quick collection of technical tips! (just start working on a feature branch and commit back the change to the branch. Some useful git commands will follow for additional jobs: forking, create new branch, etc.)

git clone -b feature/srw-docker-v1.0.1 https://github.com/jkbk2004/ufs-srweather-app

cd path to file to work modify file

check status and branch name again

git status

git branch

commit the change to the feature branch

git add -A

git commit -m"description of change"

git push origin feature/srw-docker-v1.0.1

sphinx usage:

https://github.com/jkbk2004/ufs-srweather-app/tree/develop/docs/UsersGuide

https://github.com/jkbk2004/ufs-srweather-app/blob/develop/docs/UsersGuide/README
