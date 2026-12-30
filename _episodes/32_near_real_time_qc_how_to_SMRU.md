---
title: "Near Real Time (NRT) and Delayed Mode (DM) Animal Tagging Location Data Quality Control (QC) Process: SMRU"
teaching: 120
exercises: 0
questions:

- "Use cases for NRT and DM satellite QC processes"
- "What are the pre-requisite for NRT and DM QC processes"
- "How to receive metadata & data access from PI to set up satellite data harvesting"
- "How to use the metadata to create a config file"
- "How to push that config file somewhere so it can be processed regularly by the RT process"
- "How to process a dataset that is no longer real-time - delayed-mode"
---

## Use cases for NRT and DM satellite QC Process

### Near Real Time (NRT): an active project which satellite data for animal locations are steamed to vendor's portal in near real-time

- The OTN satellite NRT pipeline download data, run QC and upload to the OTN satellite database.
- If permitted by PI, daily updated animal tracks will be published to OBIS.

Note: A NRT project should moved to DM if no updates for 7 days on vendor's portal. This will avoid to waiting time and resource to process inactive datasets.

### Delayed Mode (DM): satellite data are submitted offline (from a completed project or no access to vendor portal)

- Only run QC one time and upload animal tracks to the OTN satellite database. 
- If permitted by PI, the QCed animal tracks will be published to OBIS.


## What are the pre-requisite for NRT and DM 

- The project and satellite tag metadata have been loaded into an OTN Node
- **NRT Mode** requires PI to share login to SMRU portal with OTN
- **DM** requries PI download satellite data from vendor portal and submit an OTN node


## How to receive metadata & access to satellite data from PI
### Metadata
The minimum metadata required by the QC process are: 

1. species common name. 
2. species scientific name. 
3. release site (e.g., Sable Island). 
4. release country. 
5. SMRU campaign id(s) (e.g., ct190). 


### Data access

- NRT mode:

Ensure you have the researcher's username and password to access the data on the [SMRU server](https://www.smru.st-andrews.ac.uk/protected/technical.html). The server page is accessible to anyone to view SMRU tag deployments by registered project, but access to data within individual deployment "campaigns" are behind a WAF. 

Once you have the researcher's username and password, these can be entered in the config file `harvest` block.

- Delayed-mode: ArgosQC process

1. Create a Gitlab issue using the `QC SMRU Satellite Tag Tracks` template

<img width="380" height="429" alt="image" src="https://github.com/user-attachments/assets/4e1e3ca7-f40d-4cd6-a519-e786ae8938f8" />

2. Contact PI to determine SMRU campaign identifier (CID). PI submitted .mdb file(s) to OTN

3. Launch [`ArgosQC_SMRU_Project` notebook](https://jphub.oceantrack.org/user/satnrt/notebooks/rt-sat-to-obis/ArgosQC_SMRU_Project.ipynb)

    - Run the first cell and fill in Widgets: 
       - Select **otn** from the program dropdown
       - Select **Completed: delay mode** radio button
       - Fill in SMRU campaign ID e.g. `vc08`
       - For projects already loaded into the OTN node e.g. `vmlppws`; Otherwise leave it as "unknown".

       
<img width="514" height="404" alt="image" src="https://github.com/user-attachments/assets/a1301c97-6cc5-4635-9814-7dae591cab85" />


  - Run the second cell to upload `cid`.mdb file to designated location
  
  - Run the third cell to extract the `deployments` table:
      - Observe each deployment and determine if any tag(s) should be excluded
   
    
<img width="1007" height="451" alt="image" src="https://github.com/user-attachments/assets/b41f4ae7-dcbd-4e38-b74f-2285a701878c" />

  - Run the forth cell to match tag_ref to OTN satellite tag catalognumber
       - Supply your auth file (.kdbx)
       - Observe satellite tag(s) in OTN Node for specified collectioncode (e.g. `vmlppws`)
       - Go through the list of deployments (from .mdb), `Save` possible matching tag(s) and related animal(s) by PTT and BODY with tag catalognumber from OTN Node.
<img width="1112" height="666" alt="image" src="https://github.com/user-attachments/assets/019e0db8-bd00-4cad-901b-f4e91ff21dbc" />

      - User can Remove (unmatch) previously matched pair(s)
      
      <img width="1008" height="338" alt="image" src="https://github.com/user-attachments/assets/0c2a4822-b55f-499a-86e5-34e0b62e80dd" />

  - Run the fifth cell to exclude tag_refs which are not part of the project (if any)
  
  - Fill in below information and run the sixth cell
  ```
  common_name = 'common_name'
  species = 'species'
  release_site = 'release_site'
  state_country = 'state_country'
```
  - Parse the output `smru_qc config file` path to the Gitlab ticket.

  <img width="956" height="754" alt="image" src="https://github.com/user-attachments/assets/61fb9076-659a-4ba8-b3d3-80584f508648" />

  - Run the seventh cell to manually run ArgosQC on the .mdb dataset (will take 10 to 30 minutes depends on number of tags and deployment duration).
  - Run the eighth cell show QCed summary report for evaluation
  
  <img width="938" height="683" alt="image" src="https://github.com/user-attachments/assets/7521693c-c52d-4512-9209-cf67e443b62f" />

  - Run the nineth cell to obtain `ssmoutputs_<cid>_nrt.csv` and attach to the Gitlab ticket.

  - Run the last cell to upload QCed tracks to OTNSAT Database. And copy the information into the Gitlab ticket.

🐟 ~ Paste into issue: loaded "ssmoutputs_vc08_nrt.csv" into satdelay.otn_vc08.
    
<img width="1068" height="403" alt="image" src="https://github.com/user-attachments/assets/b05163f2-acf7-47d2-a381-4372791ef745" />

## How to use the metadata to create a config file
All details for constructing `ArgosQC` config files are in this [Jupyter notebook](https://github.com/ocean-tracking-network/rt-sat-to-obis/blob/add_conda_env/ArgosQC_SMRU_Project.ipynb)

## How to push that config file somewhere so it can be processed regularly by the RT process
Details on how to do this are in this [Jupyter notebook](https://github.com/ocean-tracking-network/rt-sat-to-obis/blob/add_conda_env/ArgosQC_SMRU_Project_Config.ipynb)

## How to process a dataset that is no longer real-time - delayed-mode
Tag datasets that are no longer real-time (deployments have ended) may be processed in the same manner as real-time datasets, except that the QC process only needs to be run once.

