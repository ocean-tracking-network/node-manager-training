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

We can fix, verify, and load the telemetry data through the `movers - 2 - Load telemetry` Nodebook. There are two steps listed as "optional" in the notebook, and you may need to run them before your telemetry is loaded. We will explain these now; make sure you know whether or not you need them in a given scenario. Both, however, require as input a folder containing only the file(s) on which you want to operate, so it is useful to set these up ahead of time.

### Optional Step One: Extract Telemetry from Exported VDAT CSV Files

In certain circumstances- most commonly active tracking- you may have a CSV file exported by VDAT but no bespoke telemetry file. Since you need a telemetry file to properly follow the Movers process, we have provided a parser that will process your exported CSV and produce a telemetry file out of the data within. Note that we are only rearranging the data in the metadata file, not interpolating positions, so any gaps in the CSV will be reflected in the manufactured telemetry. 

The following parameters are required: 
* The input folder, a folder containing only the file you want processed. 
* The output folder, where you will save the output file.
* The output filename, under which the file will be saved. By default, it will save in the output folder under the name 'output.csv'; it is recommended you change the 'output.csv' part of the path only. 

The next cell will produce the synthesized telemetry- that is, by extracting the lat/lon and time of every event recorded in the VDAT export, we can create an approximate telemetry for the platform. Continue running the cells to inspect the synthetic telemetry, and if it is satisfactory, run the last cell to save it to the specified output path as a .csv file. 

**Please note** that if you have created a telemetry file with this step, the next step is **not optional.**  We cannot derive platform IDs and mission IDs from the VDAT export, so you will need to manually add them with the cells in the **Optional Step Two** section. 

### Optional Step Two: Combine telemetry files from multiple missions or platforms/Assign mission or platform IDs

You may find yourself with multiple telemetry files associated with a single mission. Since our process is designed to load one mission metadata file with one telemetry file, these will need to be combined. These cells provide that functionality to you. Additionally, if you have a telemetry file that does not include a mission ID or platform ID (like you'd get from Optional Step One), you can add them manually here. 

There are three cells in this section. The first allows you to unify column names across your files. Since our code depends on having specific column names (timestamp/latitude/longitude/mission_id/platform_id), but incoming telemetry files may use different naming conventions, you can use this cell to map column names in your telemetry files to their appropriate destinations. The left-hand values in these cells are the appropriate column names, while the right-hand values are comma-separated lists of potential column names that may include the appropriate data. If you do not see column names relevant to you, you may add them before loading (i.e, if your latitude data is stored in a column called 'decimalLat', you would change the entry next to "latitude" from "['decimalLatitude', 'lat']" to "['decimalLatitude', 'lat', 'decimalLat']").

For example, suppose you had three telemetry files: one stores time data in "timestamp", one stores it in "date", and one stores it in "datetime". Since the telemetry loading step needs all timestamp data to be in a 'timestamp' column, you would set up the appropriate column names in this cell and then run it. In subsequent cells and the output from this step, all of the above columns would be renamed to 'timestamp' and treated as such in the final telemetry file. Note that **this does not change your original files**- it is non-destructive to your original data, so if you make a mistake, you can run this step again with no risk of lost data. 

Once you have correctly configured your column mappings, fill in the source folder and destination filename. The folder should contain **only** the telemetry file or files you want to fix. By default the output file will be written to that folder, under the name 'fixed_output.csv'.

You may now run the third cell in this step. When you do, you will be presented with a set of fillable text fields for each file in the provided folder. You will here need to fill in the appropriate Mission IDs and Platform IDs for each file. These will need to match what you have already loaded in step one. Once you are done, press the button to finish the step, and the output file will be written to  your telemetry folder. This output file is what you will load in subsequent steps. 

### User Input
When you are finished with these steps- or if you never needed to run them to begin with- you may move on to the rest of the notebook. Some input is required from you:

1. `schema`: The project collectioncode. Include the relevant project code, in lowercase, between the quotes.
      
1. `table_suffix`: Within the quotes, please add your custom table suffix. We recommend using `year_month` or similar, to indicate the most-recently downloaded instrument, e.g. `2024_03`. 
     
1. `telemetry_file`: The path to the telemetry data to be loaded. Ensure the filepath is enclosed in quotation marks.

![image](https://github.com/ocean-tracking-network/node-manager-training/assets/68606079/4bd40123-23d1-4816-9c44-a64f391b93de)

* Note: if multiple telemetry files are submitted use the `Optional: Combine telemetry files from multiple missions/platforms` section detailed above to combine them. 

![image](https://github.com/user-attachments/assets/1adbdc8a-0ee7-4206-8b7a-eec72b654963)

There is a cell here that constructs the names of the telemetry files according to our standard and your provided input. **Do not** change anything in this cell. The sole exception is the raw_missions variable, which may be changed if your missions table(i.e, `c_moving_platform_missions_table_stuffix`) is nonstandard. Under no other circumstances should you change this cell.
   
4. Run the `verify_telemetry_file` cell to check that the telemetry file passes basic formatting checks.

5. When Verification has passed, you can run the subsequent two cells to load the file into the schema's telemetry table. 

5. Check off the step and record the `c_moving_platform_telemetry` name in the Gitlab ticket.

`- [ ] - NAME load raw telemetry files (movers-2 notebook) **(:fish: table name: c_moving_platform_telemetry_yyyy**)`

6. Run the `Verify Telemetry Table` cell to ensure that the telemetry table was properly created. 

7. Once the telemetry table has been created, run the cell under the 'Join Tables' heading. This creates a unified `moving_platform_mission_telemetry` table, which contains both datasets and links them together. This is important for future loading steps.

8. Finally, run the `Verify Joined Table` step to ensure that the table has been properly created. 

9. Check off the step and record the `moving_platform_mission_telemetry` name in the Gitlab ticket.

`- [ ] - NAME combine mission metadata with telemetry (movers-2 notebook) **(:fish: table name: moving_platform_mission_telemetry_yyyy)**`


After this, much of the loading process is the same as in the rest of our [Detection Loading process](https://ocean-tracking-network.github.io/node-manager-training/10_Detections/index.html). As in that process, you will load the raw detections and events through `detections-1`, `events-1`, and `events-2`. We recommend using the detection loading lesson as reference for these steps. When you have completed `events-2` and loaded the detection data up to that point, you will need to start on `movers-3`, so we will pick up from there.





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
