---
title: "Moving Platform: Mission Metadata, Telemetry and Detection Loading"
teaching: 150
exercises: 0
questions:
- "What are considered moving platforms. What are the use cases?"
- "How do I load moving platform metadata, telemetry data, and detections into the Database?"
objectives:
- "Understand the workflow for moving platform workflow in the OTN system"
- "Learn how to use the `Movers` notebooks"
- "Known issues and shooting tips"
keypoints:
- "OTN supports processing of slocum and wave glider detections, detections from other mobile platforms (ship-board receivers, animal-mounted receivers, etc.), and active tracking (reference https://oceantrackingnetwork.org/gliders/)."
- "OTN is able to match detections collected by moving platforms as long as geolocation data is provided."
- "`mission metadata`, `telemetry data` and `detection data` should be submitted prior to the Moving platform data loading process."
---

In most cases, loading Moving Platform (or just 'Movers') data is much the same as loading any other metadata. It is complicated, however, by the need for two additional files: a metadata file representing the platforms' mission metadata, and a telemetry file representing its position through space and time. Although you will need both of these files, we are able to fill some gaps regarding the telemetry. If you have both of those, though, the loading process will otherwise be very familiar. 

Here is the Work item checklist in the OTN Gitlab `Moving Platforms` template, for reference:

~~~
# Moving Platforms

metadata: **(put metadata plone link here)**

data: **(put data plone link here)**

telemetry: **(put telemetry plone link here)**

- [ ] - NAME add label *'loading records'*
- [ ] - NAME add label *'Gliders/Movers'*
- [ ] - NAME verify raw mission metadata file (`movers-1` notebook)
- [ ] - NAME load raw mission metadata file (`movers-1` notebook)**(:fish: table name: c_moving_platform_missions_yyyy)**
- [ ] - NAME load raw telemetry files (`movers-2` notebook) **(:fish: table name: c_moving_platform_telemetry_yyyy**)
- [ ] - NAME create telemetry table from raw table (`movers-2` notebook) **(:fish: table name: moving_platform_telemetry_yyyy**)
- [ ] - NAME verify telemetry table (`movers-2` notebook) 
- [ ] - NAME combine mission metadata with telemetry (`movers-2` notebook) **(:fish: table name: moving_platform_mission_telemetry_yyyy)**
- [ ] - NAME verify joined table (`movers-2` notebook)
- [ ] - NAME load to raw detections (if detections available) (`detections-1` notebook) **(:fish: table name: c_detections_yyyy)**
- [ ] - NAME verify raw detections table (if detections available) (`detections-1` notebook)
- [ ] - NAME load raw events (if events available) (`events-1` notebook) **(:fish: table name: c_events_yyyy )**
- [ ] - NAME load raw events to events table (if events available) (`events-2` notebook)
- [ ] - NAME load to detections_yyyy_movers (if detections available) (`movers-3` notebook) **(:fish: put number of detections here)**
- [ ] - NAME compare detections to telemetry (if detections available) (`movers-3b` notebook)
- [ ] - NAME delete self detections (if detections available) (`movers-3` notebook) **(:fish: add number of detections removed here)**
- [ ] - NAME add time drift factors (if events available) (`movers-3` notebook) **(:fish: put affected years here)**
- [ ] - NAME timedrift correction for affected detection (if detections available) (`movers-3` notebook) **(:fish: put affected years here)**
- [ ] - NAME verify timedrift corrections (if detections available) (`movers-3` notebook)
- [ ] - NAME verify detections_yyyy_movers (looking for duplicates) (if detections available) (`movers-3` notebook)
- [ ] - NAME load to sensor match (if detections available) (`movers-3` notebook) **(:fish: put affected years here)**
- [ ] - NAME load formatted telemetry tables (`movers-4` notebook) **(:fish: put affected years here)**
- [ ] - NAME load moving_platform_as_receiver table (`movers-4` notebook)
- [ ] - NAME load into vw_detections_yyyy_movers (if detections available) (`movers-4` notebook) **(:fish: put affected years here)**
- [ ] - NAME load view detections into otn_detections_yyyy (if detections available) (`movers-4` notebook) **(:fish: put affected years here)**
- [ ] - NAME verify otn_detections_yyyy (if detections available) (`movers-4` notebook)
- [ ] - NAME create mission and receiver records in moorings (`movers-4` notebook)
- [ ] - NAME check for missing receiver metadata (`detections-3b notebook`)
- [ ] - NAME check for missing data records (`detections-3c notebook`)
- [ ] - NAME load download records (if events available) (`events-3` notebook)
- [ ] - NAME verify download records (if events available) (`events-3` notebook)
- [ ] - NAME process receiver configuration (if events available) (`events-4` notebook)
- [ ] - NAME label work item with *'Verify'*
- [ ] - NAME reassign work item to OTN data analyst for final steps
- [ ] - NAME match tags to animals (`detections-4` notebook)
- [ ] - NAME overwrite sentinel tags with animal tags (`detections-4b` notebook)
- [ ] - NAME do sensor tag processing (`detections-5` notebook)

~~~

# Loading Mission Metadata

Moving platform mission metadata should be reported to the Node in the template provided here: [Moving Platforms Metadata](https://members.oceantrack.org/data/data-collection). This spreadsheet file will contain one or more missions (rows) of the moving platform: identifiers, instruments used, and deployment/recovery times.

Always begin by inspecting the `MOVING PLATFORMS METADATA` spreadsheet, whether or not you were the one to fill it in. If you need to make any modifications, we recommend you save a revised version with the suffix `_QCed.xlsx`.
   
Check for any missing or inconsistent information or formatting issues in the **essential** columns. As in other metadata files, essential columns are those with a dark green column header. The names of essential columns and some example data are shown below:

 * PLATFORM_ID: e.g. `OTN-Gl-1`.
 * OTN_MISSION_ID: e.g. `OTN-Gl-1-20231003T1456` (Note: otn_mission_id is an internal unique identifier which can be constructed as `platform_id + deploy_date_time`). Recommend this format to comply with OTN and also match the `Dataset ID` of [IOOS US Glider DAC ERDDAP Datasets](https://gliders.ioos.us/erddap/info/index.html?page=1&itemsPerPage=1000).
 * INS_MODEL_NO: e.g. `VMT`
 * INS_SERIAL_NO: e.g. `130000`
 * DEPLOY_DATE_TIME: e.g. `2023-10-03T14:56:00`
 * DEPLOY_LAT: e.g. `16.7428`
 * DEPLOY_LONG: e.g. `-24.7889`
 * RECOVER_DATE_TIME: e.g. `2023-12-03T12:00:00`
 * RECOVERED: (y/n/l)
 * RECOVER_LAT:  e.g. `16.9251`
 * RECOVER_LONG: e.g. `-25.4713`
 * DATA_DOWNLOADED: (y/n)
 * DOWNLOAD_DATE_TIME: e.g. `2024-06-11T00:00:00`
 * FILENAME: e.g. `VMT_130000_20240616_133100.vrl` (Note: prefer original downloads).

Note also that while the TRANSMITTER and TRANSMIT_MODEL columns are not strictly essential, having them filled out will help reduce self-detections.

   
When your data is ready, begin by using the `movers - 1 - Load Mission Metadata` Nodebook to load the spreadsheet into the appropriate `mission_table`, following the steps below.


### User Input
Cell three of the notebook requires input from you. This information will be used to load the raw mission CSV and to create a new raw mission table in the database.

1. `schema`: The project collectioncode. Include the relevant project code, in lowercase, between the quotes.
      
1. `table_suffix`: Within the quotes, please add your custom table suffix. We recommend using `year_month` or similar, to indicate the most-recently downloaded instrument, e.g. `2024_03`. 
     
1. `mission_file`: The path to your filled-out mission metadata XLSX. Ensure the filepath is enclosed in quotation marks.


![image](https://github.com/user-attachments/assets/6cd37388-f012-4a7c-9bb6-7976af5cc1f1)

Once you have added your input and run the first three cells, you may begin running the cells under the 'Verify Mission Metadata' heading. You will be asked to select the appropriate worksheet within the Excel file, which is whichever sheet contains the data you wish to load. The subsequent cells will verify that the data is ready to load, and then create the mission table and load the metadata into it. 

Once you have run all of the cells, you can check off the appropriate step and record the `mission_table` name in the Gitlab ticket.

`- [ ] - NAME load raw metadata file (movers-1 notebook)**(:fish: table name: c_moving_platform_missions_yyyy)**`

You can now proceed to `movers - 2 - Load Telemetry`.

# Loading Telemetry Data

Telemetry is contained in a separate file from mover metadata, so make sure to inspect it prior to loading as well. 

Telemetry differs from most other types of metadata in that while certain **kinds** of data are required, there is not necessarily a standard set of **names** for the columns. This is not a problem- although the OTN code operates on the assumption of certain column names, the notebook will give you the opportunity to specify which columns in your telemetry file map to which terms. Regardless of their names, the following kinds of data must be present:

 * A column representing the timestamp of the telemetry event.
 * A column representing the latitude of the telemetry event. 
 * A column representing the longitude of the telemetry event.

 You will also need the following, but if your file does not have them, the notebook will give you the opportunity to add them. 

 * A column representing the platform_id of the moving platform on which the telemetry event took place.
 * A column representing the mission_id of the misson in which the platform participated. 

We can fix, verify, and load the telemetry data through the `movers - 2 - Load telemetry` Nodebook. There are two steps listed as "optional" in the notebook, and you may need to run them before your telemetry is loaded. We will explain these now; make sure you know whether or not you need them in a given scenario. Both, however, require as input a folder containing only the file(s) on which you want to operate, so it can be useful to set these up ahead of time.

### Optional Step One: Extract Telemetry from Exported VDAT CSV Files

In certain circumstances- most commonly active tracking- you may have a CSV file exported by VDAT but no bespoke telemetry file. Since you need a telemetry file to properly follow the Movers process, we have provided a parser that will process your exported CSV and produce a telemetry file out of the data within. Note that we are only rearranging the data in the metadata file, not interpolating positions, so any gaps in the CSV will be reflected in the manufactured telemetry. 

The following parameters are required: 
* The input folder, a folder containing only the file you want processed. 
* The output folder, where you will save the output file.
* The output filename, under which the file will be saved. By default, it will save in the output folder under the name 'output.csv'; it is recommended you change the 'output.csv' part of the path only. 



### User Input
Cell three requires input from you. This information will be used to get the telemetry CSV and to be able to create a new raw telemetry table in the database.

1. `table_suffix`: e.g. `2024_03` 
	* Within the quotes, please add your custom table suffix. We recommend using `year_month` or similar.

1. `schema`:  'collectioncode'
    * Please edit to include the relevant project code, in lowercase, between the quotes.

1. `telemetry_file`: '/path/to/telem_file'
    * Paste a filepath to the relevant CSV file. The filepath will be added between the provided quotation marks.

![image](https://github.com/ocean-tracking-network/node-manager-training/assets/68606079/4bd40123-23d1-4816-9c44-a64f391b93de)

* Note: if multiple telemetry files are submitted use the `Optional: Combine telemetry files from multiple missions/platforms` section to combine them. 

![image](https://github.com/user-attachments/assets/1adbdc8a-0ee7-4206-8b7a-eec72b654963)


3. Run the `Prepare the telemetry file to be uploaded` cell to map the spreadsheet comlumns to Database columns.
![image](https://github.com/ocean-tracking-network/node-manager-training/assets/68606079/d03c04da-194c-4d8e-9808-b7d7c7afc687)

   
4. Run the `verify_telemetry_file` and `Upload the telemetry file to raw table` cells to load the telemetry data (.xlsx or .csv) file into the `raw_telemetry` table.

5. Check off the step and record the `c_moving_platform_telemetry` name in the Gitlab ticket.

`- [ ] - NAME load raw telemetry files (movers-2 notebook) **(:fish: table name: c_moving_platform_telemetry_yyyy**)`

 6. Run the `Create the telemtry table for joining to missions` and `verify_telemetry_table` cell to create and load `telemetry` table (e.g. moving_platform_telemetry_2024_03).

 7. Check off the step and record the `moving_platform_telemetry` name in the Gitlab ticket.

`- [ ] - NAME create telemetry table from raw table (movers-2 notebook) **(:fish: table name: moving_platform_telemetry_yyyy**)`

 
8. Run the `movers - 2 - Load telemetry` notebook: `verify_missions_table`, `create_joined_table`, and `verify_telemetry_table` cells to create the moving_platform_mission_telemetry table:

9. Check off the step and record the `moving_platform_mission_telemetry` name in the Gitlab ticket.

`- [ ] - NAME combine mission metadata with telemetry (movers-2 notebook) **(:fish: table name: moving_platform_mission_telemetry_yyyy)**`


# Loading Raw Detections and Events

These detailed steps and explanations are the same as [https://ocean-tracking-network.github.io/node-manager-training/10_Detections/index.html](https://ocean-tracking-network.github.io/node-manager-training/10_Detections/index.html) `Convert to CSV` section, `detections - 1 - load csv detections` section, `events - 1 - load events into c_events_yyyy` section and `events - 2 - move c_events into events table` section. Please use the above Detection Loading process as reference.

- The related detections may now be processed. Detection data should be reported to the Node as a collection of raw, **unedited** files. These can be in the form of a zipped folder of `.VRLs`, a database from Thelma Biotel or any other raw data product from any manufacturer. 

Visual Inspection

Once the files are received from a researcher, the Data Manager should first complete a visual check for formatting and accuracy.

Things to visually check:

- Do the files appear edited? Look for `_edited` in file name.
- Is the file format the same as expected for that manufacturer? Ex. `.vrl` for Innovasea - not `.csv` or `rld` formats.

# Convert to CSV

Once the raw files are obtained, the data must often be converted to `.csv` format by the Node Manager. There are several ways this can be done, depending on the manufacturer.

**For Innovasea**
- VUE  (Obsolete, prefer Fathom Connect unless receiver unsupported)
    - Open a new `database`
    - Import all the `VRL` files provided
    - Select `export detections` and choose the location you want to save the file
    - Select `export events` and choose the location you want to save the file
- Fathom Connect App
    - Choose "export data"
    - Select the relevant files and import into the Fathom Connect application
    - Export **all data types**, and choose the location you want to save the files
- `convert - Fathom (vdat) Export - VRL to CSV` Nodebook <a name="convertToCSV"></a>
    - This will use the `vdat.exe` executable to export from VRL/VDAT to CSV
    - Instructions for this Nodebook are in the `Detections` lesson.

**For Thelma Biotel**
- Use the `ComPort` software to open the `.tbdb` file and export as CSV

**For Lotek**
- Exporting to CSV is more complicated, please reach out to OTN for specific steps for a given instrument model

For **all other manufacturers**, contact OTN staff to get specifics on the detection data loading workflow.


# detections - 1 - load csv detections

Detections-1 loads CSV detections files into a new database table. If detections were exported using `Fathom` or the `convert - Fathom (vdat) Export - VRL to CSV` Nodebook, the receiver events records will also be loaded at this stage. This is because these applications combine the detections and events data in one CSV file.

### Import cells and Database Connections

As in all Nodebooks, run the import cell to get the packages and functions needed throughout the notebook. This cell can be run without any edits.

The second cell will set your database connection. You will have to edit one section: `engine = get_engine()`
- Within the open brackets you need to open quotations and paste the path to your database `.kdbx` file which contains your login credentials.
- On MacOS computers, you can usually find and copy the path to your database `.kdbx` file by right-clicking on the file and holding down the "option" key. On Windows, we recommend using the installed software Path Copy Copy, so you can copy a unix-style path by right-clicking.
- The path should look like `engine = get_engine('C:/Users/username/Desktop/Auth files/database_conn_string.kdbx')`.

Once you have added your information, you can run the cell. Successful login is indicated with the following output:

~~~
Auth password:········
Connection Notes: None
Database connection established
Connection Type:postgresql Host:db.for.your.org Database:your_db_name User:your_node_admin Node:Node
~~~
{: .language-plaintext .example}


### User Input

Cell three requires input from you. This information will be used to get the raw detections CSV and to be able to create a new raw table in the database.

1. `file_or_folder_path = r'C:/Users/path/to/detections_CSVs/'`
    * Paste a filepath to the relevant CSV file(s). The filepath will be added between the provided quotation marks.
    * This can be a path to a single CSV file, or a folder of multiple CSVs.
1. `table_suffix = 'YYYY_mm'`
	  * Within the quotes, please add your custom table suffix. We recommend using the year and month (i.e, `YYYY_MM`) or similar, to indicate the most-recently downloaded instrument.
1. `schema = 'collectioncode'`
	  * Please edit to include the relevant project code, in lowercase, between the quotes.

There are also some optional inputs:
- `load_detections`: A true or false value using the table suffix you supplied.
- `stacked`: This is for Fathom exports only and refers to how they should be parsed.

Once you have added your information, you can run the cell.

### Verify Detection File and Load to Raw Table

Next, the Nodebook will review and verify the detection file(s) format, and report any error. Upon successful verification, you can then run the cell below which will attempt to load the detections into a new raw table.

The Nodebook will indicate the success of the table-creation with a message such as this:

~~~
Reading fathom files...
Loading Files...
X/X
~~~
{: .language-plaintext .example}


#### Task list checkpoint

In GitLab, this task can be completed at this stage:

`- [ ] - NAME load to raw detections ("detections-1" notebook) **(:fish: table name: c_detections_yyyy)**`

Ensure you paste the table name (ex: c_detections_YYYY_mm) into the indicated section before you check the box.

### Verify Raw Detection Table

This cell will now complete the Quality Control checks of the raw table. This is to ensure the Nodebook loaded the records correctly from the CSVs.

The output will have useful information:
- Are there any duplicates?
- Are the serial numbers formatted correctly?
- Are the models formatted correctly?

The Nodebook will indicate the sheet had passed quality control by adding a ✔️**green checkmark** beside each section.

If there are any errors, contact OTN for next steps.


#### Task list checkpoint

In GitLab, these tasks can be completed at this stage:

`- [ ] - NAME verify raw detections table ('detections-1' notebook)`

# events - 1 - load events into c_events_yyyy

Events-1 is responsible for loading receiver events files into raw tables. This is only relevant for CSVs that were **NOT** exported using `Fathom` or the `convert - Fathom (vdat) Export - VRL to CSV` Nodebook.

### Import cell

As in all Nodebooks run the import cell to get the packages and functions needed throughout the notebook. This cell can be run without any edits.

### User Inputs

Cell two requires input from you. This information will be used to get the raw events CSV and to be able to create a new raw table in the database.

1. `filepath = r'C:/Users/path/to/events.csv'`
    * Paste a filepath to the relevant CSV file. The filepath will be added between the provided quotation marks.
1. `table_name = 'c_events_YYYY_mm'`
	* Within the quotes, please add your custom table suffix. We recommend using the year and month (i.e, `YYYY_MM`) or similar, to indicate the most-recently downloaded instrument.
1. `schema = 'collectioncode'`
	* Please edit to include the relevant project code, in lowercase, between the quotes.

There are also some optional inputs:
- `file_encoding`: How the file is encoded. ISO-8859-1 is the default encoding used in VUE's event export.

Once you have added your information, you can run the cell.

### Verifying the events file

Before attempting to load the event files to a raw table the Nodebook will verify the file to make sure there are no major issues. This will be done by running the Verify Events File cell. If there are no errors, you will be able to continue.

The Nodebook will indicate the success of the file verification with a message such as this:

~~~
Reading file 'events.csv' as CSV.
Verifying the file.
Format: VUE 2.6+
Mandatory Columns: OK
date_and_time datetime:OK
Initialization(s): XX
Data Upload(s): XX
Reset(s): XX
~~~
{: .language-plaintext .example}


### Database Connection

You will have to edit one section: `engine = get_engine()`
- Within the open brackets you need to open quotations and paste the path to your database `.kdbx` file which contains your login credentials.
- On MacOS computers, you can usually find and copy the path to your database `.kdbx` file by right-clicking on the file and holding down the "option" key. On Windows, we recommend using the installed software Path Copy Copy, so you can copy a unix-style path by right-clicking.
- The path should look like `engine = get_engine('C:/Users/username/Desktop/Auth files/database_conn_string.kdbx')`.

Once you have added your information, you can run the cell. Successful login is indicated with the following output:

~~~
Auth password:········
Connection Notes: None
Database connection established
Connection Type:postgresql Host:db.for.your.org Database:your_db_name User:your_node_admin Node:Node
~~~
{: .language-plaintext .example}


### Load the events file into the c_events_yyyy table

The second last cell loads the events file into a raw table. It depends on successful verification from the last step. Upon successful loading, you can dispose of the engine then move on to the next Nodebook.

The Nodebook will indicate the success of the table-creation with the following message:

~~~
File loaded with XXXXX records.
100%
~~~
{: .language-plaintext .example}

#### Task list checkpoint

In GitLab, these tasks can be completed at this stage:

`- [ ] - NAME load raw events (events-1 notebook) **(:fish: table name: c_events_yyyy )**`

Ensure you paste the table name (ex: c_events_YYYY_mm) into the indicated section before you check the box.

# events - 2 - move c_events into events table

This Nodebook will move the raw events records into the intermediate events table.

### Import cell

As in all Nodebooks run the import cell to get the packages and functions needed throughout the notebook. This cell can be run without any edits.

### User input

This cell requires input from you. This information will be used to get the raw events CSV and to create a new raw table in the database.

1. `c_events_table = 'c_events_YYYY_mm'`
	  * Within the quotes, please add your custom table suffix, which you have just loaded in either `detections-1` or `events-1`.
1. `schema = 'collectioncode'`
	  * Please edit to include the relevant project code, in lowercase, between the quotes.

### Database Connection

You will have to edit one section: `engine = get_engine()`
- Within the open brackets you need to open quotations and paste the path to your database `.kdbx` file which contains your login credentials.
- On MacOS computers, you can usually find and copy the path to your database `.kdbx` file by right-clicking on the file and holding down the "option" key. On Windows, we recommend using the installed software Path Copy Copy, so you can copy a unix-style path by right-clicking.
- The path should look like `engine = get_engine('C:/Users/username/Desktop/Auth files/database_conn_string.kdbx')`.

Once you have added your information, you can run the cell. Successful login is indicated with the following output:

~~~
Auth password:········
Connection Notes: None
Database connection established
Connection Type:postgresql Host:db.for.your.org Database:your_db_name User:your_node_admin Node:Node
~~~
{: .language-plaintext .example}


### Verify table format

You will then verify that the c_events events table you put in exists and then verify that it meets the required format specifications.

The Nodebook will indicate the success of the table verification with a message such as this:

~~~
Checking table name format... OK
Checking if schema collectioncode exists... OK!
Checking collectioncode schema for c_events_YYYY_mm table... OK!
collectioncode.c_events_YYYY_mm table found.
~~~
{: .language-plaintext .example}

If there are any errors in this section, please contact OTN.

### Load to Events table

If nothing fails verification, you can move to the loading cell. 

The Nodebook will indicate the success of the processing with a message such as this:

~~~
Checking for the collectioncode.events table... OK!
Loading events... OK!
Loaded XX rows into collectioncode.events table.
~~~
{: .language-plaintext .example}


#### Task list checkpoint

In GitLab, these tasks can be completed at this stage:
   
`- [ ] - NAME load raw events to events table ("events-2" notebook)`


# Loading Detections for Moving Platforms

- With the telemetry and mission table, we can now upload the raw detections and promote them to the detections_yyyy_movers tables. 
- This Nodebook is analogous to `detections - 2 - c_table into detections_yyyy` and `detections - 2b - timedrift calculations`. The difference is it handles `_movers` tables. 
1. Run `movers - 3 - Load Detections` Nodebook till `Load raw dets into detections_yyyy_movers` cell to populate `detections_yyyy_movers` tables and load raw detections into them.

### User Input
Cell three requires input from you. This information will be used to get the raw detections CSV and to be able to create a new raw table in the database.

1. `table_suffix`: e.g. `2024_03` - should be the same as in the `movers - 1 - Load Mission Metadata` Nodebook.
	* Within the quotes, please add your custom table suffix. We recommend using `year_month` or similar.
     
1. `schema`:  'collectioncode'
    * Please edit to include the relevant project code, in lowercase, between the quotes.

![image](https://github.com/ocean-tracking-network/node-manager-training/assets/68606079/9e5f8bc8-d0f6-4ab8-91fa-8d932a3ca78d)

2. Run the `Load raw dets into detections_yyyy_movers` cell and note the output.

3. Check off the step and record affected years (which detections_yyyy_movers tables were updated) in the Gitlab ticket.

`- [ ] - NAME load to detections_yyyy_movers (`movers-2` notebook) **(:fish: put affected years here)**`

- Note: if no detections were promoted into detections_yyyy_movers please assign the ticket to OTN for trouble shooting.
  
4. Run the next six cells to load timedrift factors, adjustment detection datetime to detections_yyyy_movers and verify the timedrift corrections. Check off the steps in the Gitlab ticket.
   
`- [ ] - NAME timedrift correction for affected detection (`movers-3` notebook)`

`- [ ] - NAME verify timedrift corrections (movers-3 notebook)`

5. Run the next two cells to verify the detections_yyyy_movers tables. Check off the step in the Gitlab ticket.

`- [ ] - NAME verify detections_yyyy_movers (looking for duplicates) (movers-3 notebook)`

5. Run the last cell to create and load sensor match tables for movers. Check off the step and record affected years in the Gitlab ticket.

`- [ ] - NAME load to sensor match (`movers-3` notebook) **(:fish: put affected years here)**`

# Loading OTN Detections

### User Input
Cell three requires input from you. This information will be used to get the raw detections CSV and to be able to create a new raw table in the database.

1. `table_suffix`: e.g. `2024_03` - should be the same as in the `movers - 1 - Load Mission Metadata` notebook.
	* Within the quotes, please add your custom table suffix. We recommend using `year_month` or similar.
     
1. `schema`:  'collectioncode'
    * Please edit to include the relevant project code, in lowercase, between the quotes.

1. `years`:  e.g. `[2022, 2023]`
	* Enter the affected years from `movers - 3 - Load Detections`

![image](https://github.com/ocean-tracking-network/node-manager-training/assets/68606079/ca5360c7-b9fd-44a9-9c4f-84d5f194f63f)


1. Run the `create_moving_platforms_full_telemetry` cell to load to the formatted telemetry table. Check off the step and record the affected years in the Gitlab ticket.
   
`- [ ] - NAME load formatted telemetry tables (movers-4 notebook) **(:fish: put affected years here)**`


2. Run the `create_reduced_telemetry_tables` cell to load the reduced telemetry tables. Check off the step and record the affected years in the Gitlab ticket.
   
`- [ ] - NAME load reduced telemetry tables (movers-4 notebook) **(:fish: put affected years here)**`


3. Run the `create_platform_as_receiver_tables` cell to load the "glider as receiver" tables. Check off the step and record the affected years in the Gitlab ticket.
   
`- [ ] - NAME load glider as receiver tables (movers-4 notebook) **(:fish: put affected years here)**`

4. Run the `create_detections_view` and `load_view_into_otn_dets` cells to load view detections into otn_detections_yyyy tables. Check off the step and record the affected years in the Gitlab ticket.

`- [ ] - NAME load into vw_detections_yyyy_movers (`movers-4` notebook) **(:fish: put affected years here)**`

`- [ ] - NAME load view detections into otn_detections_yyyy (movers-4 notebook) **(:fish: put affected years here)**`
- Note: if no detections were promoted into detections_yyyy_movers please assign the ticket to OTN for trouble shooting.

5. Run the `verify_otn_detections` cell to verify the `otn_detections_yyyy` tables. Check off the step in the Gitlab ticket.

`- [ ] - NAME verify otn_detections_yyyy (movers-4 notebook)`

6. Run the `load_platforms_to_moorings` cell to verify the `moorings` tables. Check off the step in the Gitlab ticket.

`- [ ] - NAME create mission and receiver records in moorings (movers-4 notebook)`

# events - 3 - create download records

This Nodebook will promote the events records from the intermediate `events` table to the final `moorings` records. Only use this Nodebook after adding the receiver records to the moorings table as this process is dependant on receiver records.

**NOTE**: as of November 2024 the below Nodebooks do no support the Movers data. This will be completed shortly.

### Import cells and Database connections

As in all Nodebooks run the import cell to get the packages and functions needed throughout the notebook. This cell can be run without any edits.

The second cell will set your database connection. You will have to edit one section: `engine = get_engine()`
- Within the open brackets you need to open quotations and paste the path to your database `.kdbx` file which contains your login credentials.
- On MacOS computers, you can usually find and copy the path to your database `.kdbx` file by right-clicking on the file and holding down the "option" key. On Windows, we recommend using the installed software Path Copy Copy, so you can copy a unix-style path by right-clicking.
- The path should look like `engine = get_engine('C:/Users/username/Desktop/Auth files/database_conn_string.kdbx')`.

Once you have added your information, you can run the cell. Successful login is indicated with the following output:

~~~
Auth password:········
Connection Notes: None
Database connection established
Connection Type:postgresql Host:db.for.your.org Database:your_db_name User:your_node_admin Node:Node
~~~
{: .language-plaintext .example}


### User Inputs

Information regarding the tables we want to check against is required. Please complete `schema = 'collectioncode'`, edited to include the relevant project code, in lowercase, between the quotes.

Once you have edited the value, you can run the cell.

### Detecting Download Records

The next cell will scan the `events` table looking for data download events, and attempt to match them to their corresponding receiver deployment.

You should see output like this:

~~~
Found XXX download records to add to the moorings table
~~~
{: .language-plaintext .example}


The next cell will print out all the identified download records, in a dataframe for you to view.

### Loading Download Records

Before moving on from this you will need to confirm 2 things:

1. Confirm that **NO Push** is currently ongoing
1. Confirm `rcvr_locations` for this schema have been verified.

If a Push is ongoing, or if verification has not yet occurred, you **must** wait for it to be completed before processing beyond this point.

If everything is OK, you can run the cell. The Nodebook will indicate success with a message like:

~~~
Added XXX records to the moorings table
~~~
{: .language-plaintext .example}


#### Task list checkpoint

In GitLab, this task can be completed at this stage:

`- [ ] - NAME load download records ("events-3" notebook)`

### Verify Download Records

This cell will have useful information:
- Are the instrument models formatted correctly?
- Are receiver serial numbers formatted correctly?
- Are there any other outstanding download records which haven't been loaded?

The Nodebook will indicate the table has passed verification by the presence of ✔️**green checkmarks**.

If there are any errors, contact OTN for next steps.


#### Task list checkpoint

In GitLab, this task can be completed at this stage:

`- [ ] - NAME verify download records ("events-3" notebook)`

# events-4 - process receiver configuration

This Nodebook will process the receiver configurations (such as MAP code) from the events table and load them into the schema's `receiver_config` table. This is a new initiative by OTN to document and store this information, to provide better feedback to researchers regarding the detectability of their tag programming through time and space.

There are many cells in this Nodebook that display information but no action is needed from the Node Manager.

### Import cells and Database connections

As in all Nodebooks run the import cell to get the packages and functions needed throughout the notebook. This cell can be run without any edits.

The second cell will set your database connection. You will have to edit one section: `engine = get_engine()`
- Within the open brackets you need to open quotations and paste the path to your database `.kdbx` file which contains your login credentials.
- On MacOS computers, you can usually find and copy the path to your database `.kdbx` file by right-clicking on the file and holding down the "option" key. On Windows, we recommend using the installed software Path Copy Copy, so you can copy a unix-style path by right-clicking.
- The path should look like `engine = get_engine('C:/Users/username/Desktop/Auth files/database_conn_string.kdbx')`.

Once you have added your information, you can run the cell. Successful login is indicated with the following output:

~~~
Auth password:········
Connection Notes: None
Database connection established
Connection Type:postgresql Host:db.for.your.org Database:your_db_name User:your_node_admin Node:Node
~~~
{: .language-plaintext .example}


### User Inputs

Information regarding the tables we want to check against is required. Please complete `schema = 'collectioncode'`, edited to include the relevant project code, in lowercase, between the quotes.

Once you have edited the value, you can run the cell.

### Get Receiver Configuration

Using the receiver deployment records, and the information found in the `events` table, this cell will identify any important configuration information for each deployment. A dataframe will be displayed.

The following cell ("Process receiver config") will extrapolate further to populate all the required columns from the `receiver_config` table. A dataframe will be displayed.

### Processed Configuration

Run this to see the rows that were successfully processed from the `events` table. These will be sorted in the next step into (1) duplicates, (2) updates, and (3) new configurations. Of the latter two, you will be able to select which ones you want to load into the database.

### Incomplete Configuration

Run this cell to see any rows that could not be properly populated with data, i.e, a missing frequency or a missing map code. This will usually happen as a result of a map code that could not be correctly processed. These rows will not be loaded and will have to be fixed in the events table if you want the configuration to show up in the `receiver_config` table.

### Sort Configuration

All processed configurations are sorted into (1) duplicates, (2) updates, and (3) new configurations. Of the latter two, you will be able to select which ones you want to load into the database in future cells.

### Duplicates

No action needed - These rows have already been loaded, and there are no substantial updates to be made.

### Updates

Action needed - These rows have incoming configuration from the `events` table that represent updates to what is already in the table for a given catalognumber at a given frequency. Example: a new version of VDAT exported more events information, and we would like to ensure this new informatiuon is added to existing records in the `events` table.

Select the rows using the checkboxes that you want to make updates to, then run the next cell to make the changes.

You should see the following success message, followed by a dataframe:

~~~
XX modifications made to receiver config table.
~~~
{: .language-plaintext .example}


### New Confirguration

These rows are not already in the receiver configuration table. 

Select the rows using the checkboxes that you want to add to the database, then run the next cell to make the changes.

You should see the following success message, followed by a dataframe:

~~~
XX modifications made to receiver config table.
~~~
{: .language-plaintext .example}


#### Task list checkpoint

In GitLab, this task can be completed at this stage:

`- [ ] - NAME process receiver configuration ("events-4" notebook)`


# Final Steps

The remaining steps in the GitLab Checklist are completed outside the Nodebooks.

First: you should access the Repository folder in your browser and ensure the raw detections are posted in the `Data and Metadata` folder.

Finally, the Issue can be passed off to an OTN-analyst for final verification in the database.

# Troubleshoot Tips and Resources

1. To visualize detections along telemetries use: `movers - 2b - Compare detections to telemetry` 
  - `Gantt Chart of Detections vs Telemetry`
  - `Missing Telemetry Graph`

# Known issues and Limitations

1. `events - 3 - create download records` does not support moving platform as of Nov-2024.

{% include links.md %}
