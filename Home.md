AUS-build-test Run Status:

1) None-container

|                             | hpc-stack | SRW     | MRW     |
|-----------------------------|-----------|---------|---------|
| Orion                       | intel     | intel   | intel   |
| Cheyenne                    |           |         |         |
| AWS                         | gnu-9.3   | gnu-9.3 | gnu-9.3 |
| GC                          |           |         |         |
| Azure                       |           |         |         |
| Ubuntu20.04                 | gnu-9.3   |         |         |
| MacOS                       |           |         |         |
| Redline cluster             |           |         |         |

 2) hpc-satck from container            


|                             | SRW       | MRW     |      
|-----------------------------|-----------|---------|
| Orion                       | intel     | intel   |         
| Cheyenne                    |           |         |         
| AWS                         |           |         |         
| GC                          |           |         |         
| Azure                       |           |         |         
| Ubuntu20.04                 |           |         |         
| MacOS                       |           |         | 
| Redline cluster             |           |         |         

Actions:

1. prepared ubuntu20.04-epic container and followed up to add libtiff-dev package in it.

hpc-build steps (aws case):

1. singularity pull ubuntu20.04-epic.sif docker://noaaepic/ubuntu20.04-epic

2. singularity build --sandbox ubuntu20.04-epic ubuntu20.04-epic.sif

3. cd ubuntu20.04-epic and make contrib dir to mount /contrib to the container

   cd ..

4. git clone -b feature/singularity https://github.com/noaa-emc/hpc-stack.git

   cd ubuntu20.04-epic

5. singularity shell -e --writable --bind /contrib:/contrib ubuntu20.04-epic
  
   cd hpc-stack

  ./setup_modules.sh -p /home/jong/hpc-stack/cloud/hpc-modules -c config/config_custom.sh

   sed -i "10 a source /usr/share/lmod/6.6/init/bash" ./build_stack.sh

   sed -i "10 a source /usr/share/lmod/lmod/init/bash" ./build_stack.sh

   sed -i '10 a export PATH=/usr/local/sbin:/usr/local/bin:$PATH' ./build_stack.sh

   sed -i '10 a export LD_LIBRARY_PATH=/usr/local/lib64:/usr/local/lib:$LD_LIBRARY_PATH' ./build_stack.sh

   sed -i '10 a export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH' ./build_stack.sh

  ./build_stack.sh -p /home/jong/hpc-stack/cloud/hpc-modules -c config/config_custom.sh -y stack/stack_custom.yaml -m
 
6. 


Other technical tips:

Need to update but a quick collection of technical tips!
(just start working on a feature branch and commit back the change to the branch. Some useful git commands will follow for additional jobs: forking, create new branch, etc.)

1. git clone -b feature/srw-docker-v1.0.1 https://github.com/jkbk2004/ufs-srweather-app

   cd path to file to work
   modify file

2. check status and branch name again

   git status

   git branch

3. commit the change to the feature branch

   git add -A

   git commit -m"description of change"

   git push origin feature/srw-docker-v1.0.1


4. sphinx usage:

   https://github.com/jkbk2004/ufs-srweather-app/tree/develop/docs/UsersGuide

   https://github.com/jkbk2004/ufs-srweather-app/blob/develop/docs/UsersGuide/README



