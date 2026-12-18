---
title: "Near Real Time (NRT) and Delayed Mode (DM) Animal Tagging Location Data Quality Control (QC) Process: Wildlife Computers"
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

### Near Real Time (NRT): an active project which satellite data for animal locations are streamed to vendor's portal in near real-time

- The OTN satellite NRT pipeline downloads data, runs QC and uploads to the OTN satellite database.
- If permitted by PI, daily updated animal tracks will be published to OBIS.

Note: A NRT project should be moved to DM if no updates for 7 days on vendor's portal. This will avoid waiting time and resource to process inactive datasets.

### Delayed Mode (DM): satellite data are submitted offline (from a completed project or no access to vendor portal)

- Only run QC one time and upload animal tracks to the OTN satellite database.
- If permitted by PI, the QCed animal tracks will be published to OBIS.

### How AODN handles IMOS NRT and DM seal & turtle data (reference implementation)

The Australian Ocean Data Network (AODN) handles IMOS NRT and DM seal and turtle data with a fairly simple organisation (there is no formal documentation, but the structure is as follows):

- **NRT**: Active deployments are QC'd in NRT, and the daily QC files are uploaded to AODN's incoming server, checked, and stored in their public S3 bucket under `ATF_Location_QC_NRT`. This directory holds only the current year's active deployments (e.g., ct189, ct190, tu126).
- **DM**: Some time after deployments end, a supervised DM QC of the final dataset is run for each campaign (e.g., ct189 and ct190 ended last month and DM QC was run the following month). These QC'd files are uploaded to AODN and stored in the S3 bucket under `ATF_Location_QC_DM`. This directory holds all past DM QC'd campaigns, each in their own directory. The file structures are the same as the NRT QC files.
- **DM QC approach**: DM QC is essentially the same as NRT QC, but decisions are made on the date-time start and end points for each track based on visual inspection of the data. Sometimes the QC is redone a few times with small adjustments to these dates to filter out problematic, extreme observations and deal with any model convergence issues (this is very rare now with newer Argos data).
- **Archival**: Some time after the DM QC'd files are uploaded, and prior to the next year's active campaigns starting, the `ATF_Location_QC_NRT` directory is emptied. AODN archives all the NRT QC files, but they are no longer publicly available as the DM QC files supersede them.

If there is a requirement or active deployments, OTN will implement NRT for Wildlife Computers tags.

## What are the pre-requisite for NRT and DM

- The project and satellite tag metadata have been loaded into an OTN Node
- **NRT Mode** requires PI to share access to the Wildlife Computers (WC) Portal with OTN (via the WC Portal sharing mechanism, using the node manager's WC Portal account email)
- **DM** requires PI to download satellite data from the vendor portal (or provide the WC Portal dataset UUIDs) and submit to an OTN node

## How to receive metadata & data access from PI
### Metadata
The minimum metadata required by the QC process are:

1. species common name.
2. species scientific name.
3. release site (e.g., Sable Island).
4. release country.
5. tag serial number(s) and PTT ID(s).

Use whatever method for obtaining these metadata from the researcher works for you.

### Data access

- NRT mode:

Ensure you have a Wildlife Computers (WC) Portal account & a security key pair set up (see 30_near_time_qc_process). Ask the researcher to setup sharing for their tag datasets via the WC Portal. The data owner(s) will need the email address the node manager used for their WC Portal user account. If the researcher does not know how to do this, refer them to the information on p. 19 in [document (p 19)](https://static.wildlifecomputers.com/Portal-and-Tag-Agent-User-Guide-2.pdf).

Once data sharing is setup, within R you can verify access to the researcher's data via the WC Portal API using the ArgosQC utility function `wc_get_collab_ids`:

  Where the `a.key` and `s.key` values are your WC access and secret key pair. Executing this function with R returns a data.frame of all data owners' (collaborators) ID's and email addresses who have set up data sharing with the node manager:
    ![](../fig/wc_owner.ids.png){width=300}

If this function does not return a data.frame (or results in an error) then data sharing has not been setup correctly in the WC Portal and you will need to troubleshoot with the researcher.

- Delayed-mode:

PI submitted the WC Portal dataset UUIDs (or downloaded satellite data) to OTN and the project and satellite tag meta data has been loaded into OTN Node.

## How to use the metadata to create a config file
All details for constructing `ArgosQC` config files are in this [Jupyter notebook](https://github.com/ocean-tracking-network/rt-sat-to-obis/blob/add_conda_env/ArgosQC_WildlifeComputers_Project_Config.ipynb).

## How to push that config file somewhere so it can be processed regularly by the RT process
Details on how to do this are in this [Jupyter notebook](https://github.com/ocean-tracking-network/rt-sat-to-obis/blob/add_conda_env/ArgosQC_WildlifeComputers_Project_Config.ipynb).

## How to process a dataset that is no longer real-time - delayed-mode
Tag datasets that are no longer real-time (deployments have ended) may be processed in the same manner as real-time datasets, except that the QC process only needs to be run once.
