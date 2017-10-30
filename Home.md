Welcome to the BIDS_conversion wiki!

To use heudiconv (a dicom to BIDS convertor) to convert your image files do the following:

1. Get docker [check with Martin]?
``
2. Pull the docker container that allows you to run heudiconv, by typing: 
`docker pull nipy/heudiconv`

docker allows you to run heudiconv without installing all the dependancies, if you want to run it without docker you will need 
    python 2.7
    nipype
    dcmstack
    dcm2niix
 

e.g. 
     docker run --rm -it -v $PWD:/data_current -v /data/SCRIPTS/BIDS_conversion/DPRC_WIP.py:/data_current/DPRC_WIP.py nipy/heudiconv -d /data_current/{subject}/* -s ADPRC_0080_F0 -f /data_current/DPRC_WIP.py -c dcm2niix -o /data_current/output

where 