Welcome to the BIDS_conversion wiki!

this page will be updated with some instructions very shortly!

     docker run --rm -it -v $PWD:/data_current -v /data/SCRIPTS/BIDS_conversion/DPRC_WIP.py:/data_current/DPRC_WIP.py nipy/heudiconv -d /data_current/{subject}/* -s ADPRC_0080_F0 -f /data_current/DPRC_WIP.py -c dcm2niix -o /data_current/output

