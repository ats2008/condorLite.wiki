
For `singularity` / `apptainer` user following  commands will be useful.
* Spawn a shell in the container.
```
apptainer shell --bind /grid_mnt/t3home/athachay/opendata_wshop/soft_dev:/code docker://cmsopendata/cmssw_7_6_7-slc6_amd64_gcc493
```
* pull the docker container into a local `sif` file. This file can be later used to make container rather than pulling the container all the time.
```
apptainer pull cmssw_7_6_7-slc6_amd64_gcc493.sif docker://cmsopendata/cmssw_7_6_7-slc6_amd64_gcc493
```
* run a script inside the container 
```
echo "Hello ! I am indside container ! " > runMe.sh
echo "ls " >> runMe.sh
chmod +x runMe.sh

apptainer exec  docker://cmsopendata/cmssw_7_6_7-slc6_amd64_gcc493 ./runMe.sh
```
* setup the default cms enviroment on a writeable directory mount
```
mkdir soft_dev
chmod -R 777 soft_dev
apptainer run --bind soft_dev:/code docker://cmsopendata/cmssw_7_6_7-slc6_amd64_gcc493 /bin/bash
```
    - currently this step fails to launch the container interactively and drop a shell in the container environment
    - This command but succeeds in setting up the proper environment / cmssw files
* clone the `POET` repo in the target destination (This is a workaround for the issue of having `git clone` not running inside the container ).
```
cd soft_dev/CMSSW_7_6_7/src/
git clone -b 2015MiniAOD https://github.com/cms-opendata-analyses/PhysObjectExtractorTool.git
```
Now one can drop into the container shell to develop and compile the code.