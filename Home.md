# Welcome to the NRG BIDS_conversion wiki!

This wiki takes you through step by step a DICOM to NIfTI conversion using heudiconv which is a DICOM to BIDS convertor. heudiconv can be found at this [link](https://github.com/nipy/heudiconv) to download, along with some  information and instructions.

In summary, you run the heudiconv program on your dicom files, passing along with it a "heuristic" python (.py ending file), which in essence is a text file, with some key information identifying specific images in your DICOM folder for conversion

e.g. for a DTI scan, you might only want to convert the main data files, and not convert the scanner generated MB reference scan or FA maps. You may want to convert the blip-up and blip-down files separately and give them a certain name (that is BIDS compatible)

If you are doing fMRI here is where you can name your different tasks or run numbers

On the main page you can download a heuristic file that I've made for the DPRC - which contains a range of image types. Or you can find more examples [here](https://github.com/nipy/heudiconv) if you click on the heuristics folder.

***

## Getting started

1. Get docker [check with Martin]?
`xxx`
2. Pull the docker container that allows you to run heudiconv, by typing: 

`docker pull nipy/heudiconv`

docker allows you to run heudiconv without installing all the dependencies (other programs it needs to run), if you want to run it without docker you will need: python 2.7, nipype, dcmstack and dcm2niix installed.

## Generate a dicominfo.tsv which contains all the fields you can use to uniquely identify images for conversion

Run the following line in the directory where you have your subject DICOM folder (my folder is called ADPRC_0080_F0, replace this with your folder name)

`docker run --rm -it -v $PWD:/data nipy/heudiconv -d /data/{subject}/* -s ADPRC_0080_F0 -f /heuristics/convertall.py -c none -o /data/output`

In the above command line:

* `docker run --rm -it`

--rm is to remove the container after running the following command and -it is to run in interactive terminal

* `-v $PWD:/data nipy/heudiconv` 

-v is for volume and is saying to assign the current location (PWD is print working directory) to a folder called /data in the contrainer

* `nipy/heudiconv`
is running the heuidiconv program

* `-d /data/{subject}/*`

where -d '{subject}/*' finds all the DICOM files ({subject} expands to a subject ID so that the expression will match any files, that start with the subject ID. 

* `-s ADPRC_0080_F0`

specifies a subject ID for the conversion. NB see here[XXX] for more info where it states that this could be a list of multiple IDs - presumably if wanted to convert more than 1 subject at a time. I have not checked this.

* `-f ~/myheuristics/convertall.py`  

attempts a heuristic implementation for this conversion, i.e. will try to convert all files

* `-c none`

states the file convertor is none, i.e. we will generate some folders and files to get us started, but no NIfTI conversion yet...

* `-o /data/output`

specifies where to output the files to, a new directory called "output" within the current one.

now if you type:

`ls -a`

for list all, you will see a hidden directory (which is not there when you just use ls) called .heudiconv

in .heudiconv/<your subject ID>/info/

is a dicominfo.tsv file containing information about all DICOM images in the folder you specified, with the subject headings that are the same as the fields in seqinfo in the heuristic file (stay with me, all will become clear)

e.g. 
     `docker run --rm -it -v $PWD:/data_current -v /data/SCRIPTS/BIDS_conversion/DPRC_WIP.py:/data_current/DPRC_WIP.py nipy/heudiconv -d /data_current/{subject}/* -s ADPRC_0080_F0 -f /data_current/DPRC_WIP.py -c dcm2niix -o /data_current/output`

