---
title: "17. Important Data Tables"
teaching: 25
exercises:
questions:
- "What other tables does the OTN Database Node maintain?"
- "How can we use the information can we find in these tables?"
- "How do we access the data in these tables?"


The OTN database contains some schemas and tables outside of the project-level schema/table structures. These contain useful information, and below is a selection of useful aggregate tables and schemas for your reference.

**1. Vendor Schema**



The OTN Node database maintains a "vendor" schema holding instrument-side, manufacturer-provided tag and receiver information. Each table is formatted to hold tag or receiver specifications for a certain manufacturer. These tables are referenced by the Nodebooks during verification processes and are a useful resource for Node Managers to do further investigations, from missing tag metadata to receiver configurations.

Some key tables:

- vendor.c_vemco_tags
- vendor.c_vemco_receivers
- vendor.c_thelma_tags
- vendor.c_thelma_receivers
- vendor.contacts_auths

Here are some useful SQL queries:

```sql
    -- search for a tag by serial number
    select * from vendor.c_vemco_tags where serial_no ='XXXXX';

    -- search for a tag by ping code
    select * from vendor.c_vemco_tags where vue_id ='XXXXX';

    -- search for a receiver by its sync ping code (note that these are not globally unique!)
    select * from vendor.c_vemco_receivers where tag_id ='XXXXX'

    -- search for a receiver by serial number
    select * from vendor.c_vemco_receivers where serial_no ='XXXXX'

    -- search for a Thelma Biotel receiver by serial
    select * from vendor.c_thelma_receivers where serial_no ='XXXXX'
```

When we identify conflicting data issues, like different tag IDs or tag life expectancies, e.g. in the tag notebook workflow, we should check which one is correct in vendor.c_vemco_tags.
![OTN Database - path of data through the system](../fig/Tag_ID_Code_check_edit.png)
![OTN Database - path of data through the system](../fig/Tag_life_check_edit.png)

Key information in the `vendor.c_vemco_tags` table:
- column `tag_fam` represents tag model type (V7, V9, V16...)
- column `vue_id` represents ping code. Note some tags (the same serials) may have several matching ping codes, e.g. if they support multiple ping codes.
- column `est_tag_life` represents a tag's expected battery life as configured, as provided from the manufacturer

When we identify conflicting data issues, like different transmitter_IDs in the deployment notebook workflow, we want to check which one is correct in `vendor.c_vemco_receivers`

When there's an instrument or instruments that are missing manufacturer specs (warning shows as below), we want to first check if we have a auth file to receive information about a researcher's gear from the manufacturer.

```sql
SELECT * FROM obis.contacts c
LEFT JOIN vendor.contacts_auths ca
ON c.contact_pk = ca.contact_pk
LEFT JOIN obis.contacts_projects cp
ON c.contact_pk = cp.contact_pk WHERE
  collectioncode = 'XXXXX'
```

![OTN Database - path of data through the system](../fig/Missing_spec_edit.png)

![OTN Database - path of data through the system](../fig/Transmitter_check_edit.png)

Details about `vendor.c_vemco_receivers` table:

- `model` represents receiver models (VR2AR, VR2Tx, VR4...)
- `tag_id` represents transmitter ID.

**2. The `obis` Schema**

The OTN Node database format aggregates project tables from across all project schemas into a centralized schema called `obis`. Key tables in this schema are representing all the collected data across the local node's project schemas.

These tables hold species and measurement, tag, listening station, ancillary instrument, researcher, and project information.

Some important tables:

- obis.scientificnames: a list of projects and their associated species, cross-referenced and corrected against the World Registry of Marine Species.

    `select * from obis.scientificnames where collectioncode = 'XXX';`

- obis.lengthtype_codes: a collection of all ways that researchers have documented subject length, linked with an associated describing entry for a standard vocabulary (often the BODC NERC vocab).

    `select * from obis.lengthtype_codes;`

- obis.lifestage_codes: a collection of all ways that researchers have documented lifestage codes and a descriptive entry from a standard vocabulary (often BODC NERC).

    `select * from obis.lifestage_codes;`

- obis.instrument_models: a collection of all ways that researchers have reported instrument model types.

    `select * from obis.instrument_models;`

- obis.institution_codes: a collection of all institutions with identifiers and other relevant information.

    `select * from obis.institution_codes;`

- obis.contacts: a collection of individual contacts, using email address as a unique identifier. Often contains individual research ID codes, especially ORCIDs: 

    `select * from obis.contacts;`

- obis.contacts_projects: a table of associations between individuals (with their unique identifier) and the projects they have been associated with.

    `select * from obis.contacts_projects where collectioncode = 'XXXXX';`

- obis.otn_animals: an inherited table, representing the aggregation of all the animal information reported and QCed from across all projects local to this database. This should **not be updated** as changes made to this table will be reflected in individual project tables.

    `select * from obis.otn_animals;`

- obis.moorings: an inherited table, representing the aggregation of all the animal information reported and QCed from across all projects local to this database. This should **not be updated** as changes made to this table will be reflected in individual project tables. It contains information about all tags, transmitters, VMTs, receivers, events, downloads, etc. In this table, the columns `basisofrecord` and `relationshiptype` distinguish which type of data it is.

    `select * from obis.moorings;`


- obis.detection_extracts_list: Maintained by the nodebook workflows, this table tracks changes to project data, and is a collection of all required detection extracts for all data pushes, with associated Gitlab issues creating the changes:

    `select * from obis.detection_extracts_list where push_date = 'YYYY-MM-DD';`

- obis.otn_resources: a collection of projects and their information:

    `select * from obis.otn_resources where collectioncode= 'XXXXX';`

- **IN GLOBAL OTN DB ONLY:** obis.loan_tracking: a collection of project loan information:

    `select * from obis.loan_tracking;`


**3. `discovery` Schema**

The OTN Node database format includes a `discovery` schema which contains many aggregations and summaries of the data contained in the OTN database. This schema can be extended by individual nodes to include new data products derived from their database, to be refreshed after each Data Push.

Key default tables in this schema include:
- discovery.all_animals: The animal biology information, scientific names, and release locations and times: 

    `select * from discovery.all_animals;`

- discovery.detection_pre_summary: summarized information about detections and their matches grouped by week: 

    `select * from discovery.detection_pre_summary`.

    Some noteworthy columns in this table:
        - `collectioncode` represents the receiver project code
        - `trackercode` represents the tag project code which is matched to the detection
        - `relationshiptype` represents the type of match (i.e. animal, unqualified, transmitter, and test)
        - `weekcollected` represents the week of the approximate detection time
        - `fieldnumber` represents the transmitter ID of the detection
        - `rcvrcatnumber` represents the unique identifier of the receiver
        - `detection_count` represents how many times this fish has been detected during that week (`min_detect_date` to `max_detect_date`)

These tables create efficient-to-query summaries of the larger holdings of the OTN database, and could be leveraged for many applications, especially creating public-facing summaries and data reports. OTN harvest and aggregates select project, contact, receiver, and tag tables from all Node `discovery` schemas to display on its Global Discovery Portal ( https://members.oceantrack.org/ ). Nodes wanting to reserve tag or receiver deployment histories can choose to leave certain `discovery` tables un-populated.

Many of the tables in the `discovery` schema are also replicated and publicly exposed via the `geoserver` and `erddap` schemas. Private, custom-designed tables can exist in the `discovery` schema of any Node, but coordination with the OTNDC team will ensure that these tables do not get harvested in the global aggregation.
