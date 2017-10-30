# Welcome to the BIDS_conversion wiki!

## To use heudiconv (a DICOM to BIDS convertor) to convert your image files do the following:

1. Get docker [check with Martin]?
`xxx`
2. Pull the docker container that allows you to run heudiconv, by typing: 

`docker pull nipy/heudiconv`

docker allows you to run heudiconv without installing all the dependencies (other programs it needs to run), if you want to run it without docker you will need: python 2.7, nipype, dcmstack and dcm2niix installed.

3. Generate a dicominfo.tsv file by running the following line in the directory where you have your subject DICOM folder (my folder is called ADPRC_0080_F0, replace this with your folder name)

`docker run --rm -it -v $PWD:/data nipy/heudiconv -d /data/{subject}/* -s ADPRC_0080_F0 -f /heuristics/convertall.py -c none -o /data/output`

In the above command line:

* `docker run --rm -it`

--rm is to remove the container after running the following command and -it is to run in interactive terminal

* `-v $PWD:/data nipy/heudiconv` 

-v is for volume and is saying to assign the current location (PWD is print working directory) to a folder called /data in the contrainer

`nipy/heudiconv`
is running the heuidiconv program

# this created the output folder with .heuriconv folders, but no NifTi conversion


e.g. 
     docker run --rm -it -v $PWD:/data_current -v /data/SCRIPTS/BIDS_conversion/DPRC_WIP.py:/data_current/DPRC_WIP.py nipy/heudiconv -d /data_current/{subject}/* -s ADPRC_0080_F0 -f /data_current/DPRC_WIP.py -c dcm2niix -o /data_current/output

where 