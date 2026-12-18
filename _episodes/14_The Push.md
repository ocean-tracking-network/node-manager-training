---
title: "Data Push"
teaching: 10
exercises: 0
questions:
- "What is a Data Push?"
- "What do I need to do as a Node Manager for a Data Push?"
- "What are the end products of a Data Push?"
objectives:
- "Understand a basic overview of a Data Push"
- "Understand what a Node Manager's responsibilities are during a Data Push"
- "Understand the format of Detection Extracts"
keypoints:
- "A Data Push is when we verify all the data in the system, fix any issues, and then provide Detection Matches to researchers"
- "As Node Managers its your responsibility to get the data into the system so OTN can verify and get it ready to be sent out"
- "Detection Extracts are the main end product of the Push"
---

## What is a Data Push?

A Data Push is when the OTN data system is re-verified and any new relevant information is sent to researchers. New data stops being brought in so that what's in the system can be reliably verified. This way any issues found can be fixed and the data can be in the best form based on the information available at that moment. Once verification is done, detections are matched across Nodes and Detection Extracts are sent out to researchers. This is also the time when summary schemas like `discovery`, `erddap`, and `geoserver` are updated with the newly verified data.

## What is the Pre-Push Schedule?

Pushes happen **three** times a year. They start on the third Thursday of the "Push months", which are February, June, and October. 

In order to accommodate the increasing number of Nodes and meet Push deadlines, we have prepared a shared pre-Push timeline for all nodes: 

![The Cycle of the Push](../fig/v2_node-manager-diagram.png) 

There are 3 important deadlines to remember:
- **Data Submission Deadline**: can be set by each Node but we recommend at least several weeks to process all incoming submissions. OTN uses the 1st of the Push month (Feb, June, Oct).
	- The date you select should leave you enough time to get all your data passed off for verification before the data loading cut-off date.
	- This date can change for each Push depending on your availability. For example, if you're going on vacation, you can set your data submission deadline date earlier.
	- This is the date you tell your collaborators / researchers.
- **Data Loading Cut-Off Date**: 9:00 AM ADT on the Monday before the 3rd Thursday of the Push months (Feb, June, Oct)
	- If this falls on a day when OTN is closed, the Data Loading Cut-Off Date will be the following day.
	- This is the date that's **MOST** important for Node Managers.
	- Open tickets must meet both of the following criteria by this date:
		1. Ready for verification (i.e. has 'Verify' label)
		2. Assigned to OTN Database staff (currently Angela or Ying)
	- Open tickets which do not meet this criteria will not make it into the Push. This includes tickets that are assigned to OTN Database staff for "loading big files", "database fixes", etc. Only verification tickets count at this stage, the rest have missed the cut-off.
- **Push Date**: the 3rd Thursday of the Push months (Feb, June, Oct)
	- This is an internally used metric and does not affect the deadlines of Node Managers
	- The date we use in the detection extract table (this is often entered when using the DB Fix notebooks, so it's still important to know)
	- The date the OTN Database team starts the Push tasks, such as matching
	- No verifications should be happening after this date

With the increased number of Nodes joining the Pushes, we are announcing the schedule for the 2027/2028, which accounts for OTN closures.    
**Note:** Please prepare in advanced and mark your calendars!

Push schedule through 2028:

| Year |Data Loading Cutoff | Push Date |
|-----------|-----------|-----------|
|2027|February 16|February 18|
|2027|June 14|June 17|
|2027|October 18|October 21|
|2028|February 14|February 17|
|2028|June 12|June 15|
|2028|October 16|October 19|

## Data Sprint Reports

In order to help Node Managers keep on track on the Pre-Push schedule, Data Sprint Reports are sent to the node Slack channels on a regular schedule during the non-Push time. These consist of reports of the upcoming deadlines, how many tickets of different types are still open, and a fish pun!

## Node Manager Roles During a Push

Node Managers have two main jobs during these times:
1. The first job is to get the Node's data loaded in time for the Data Loading Cut-Off Date. Data will be submitted by researchers on a continuous basis, but will likely increase just before a cut-off date. We recommend loading data as it arrives, to prevent a large backlog. We also recommend loading the hard tickets first.
1. The second job for Node Managers is to create and send out Detection Extracts when they are ready to be made. This will be done using the `detections - create detection extracts` Nodebook.

Once the Data Loading Cut-Off Date has passed, Node Managers are "off duty"! When it's time for Detection Extracts to be created and disseminated, a ticket will be assigned to the Node Managers, but this does **not** signify the end of the Push. There are several more "behind the scenes" steps being performed by the OTN Database team.

During this "off duty" period, Node Managers can work on tasks that don't require changing the database values. This might include updates to project repositories (Plone, etc.), issues that require emails to contributors, or initial inspection of files that weren't loaded in this push. Initial verification steps in loading notebooks _can_ be run during this stage, as long as you don't load past the "raw" tables (marked in notebooks by a stop sign).

Please refrain from interacting with the Node Database until OTN staff have announced the Push has ended and data may be loaded again.

We have created an OTNDC Bot that announces updates through OTN's node Slack channels, and will announce each node's Push status. This means all Node Managers will be notified when the Push begins and ends in a clear manner. This Bot also sends status reports about Gitlab tickets during non-Push time, to help Node Managers track and stay on top of their ticket queue, as discussed above.

## Push Reports

Once a Push is completed, statistics are gathered about the overall push as well as metrics about each Node. This process creates a snapshot of what each Node looked like at the time of that Push. The statistics tracked include metrics such as the number of tickets in the push, the number of projects a Node is managing, the total number of detections, and the size of the database.

Using this data, a push report is generated for each Node. These reports provide a summary of the push, including graphs and figures that illustrate how each node is growing over time. In addition to sharing these reports, we try to schedule a check-in meeting with nodes. These meetings are not only a chance for OTN to get information to the nodes but also for you to relay any information to us.

We want Node Managers to gain as much value as possible from the check-in meetings and reports, so we welcome feedback on the format, content, or any additional details you’d like to see included. Our goal is to ensure every Node has the insights they need to succeed.

If you have feedback or specific requests, we’re happy to address them during your check-in. Additionally, if something comes to mind outside of these meetings, please don’t hesitate to reach out to the OTNDC team. We’re always available to discuss and scope your needs with you further.

[Copy of the OTN February 2024 Push Report](../Resources/OTN_PUSH_FEBRUARY_2024_report_2024-05-02.html)

## Detection Extracts

[Detection Extracts](https://members.oceantrack.org/data/otn-detection-extract-documentation-matched-to-animals) are the main output of the Push. They contain all the new detection matches for each project. There are multiple types of detection extracts OTN creates:
- 'qualified' which contain detections collected by an array but matched to animals of other projects
- 'unqualified' which contain the unmatched or mystery detections collected by an array
- 'sentinel' which contain the detections matched to test or transceiver tags collected by an array
- 'tracker' which contains detections that have been mapped to animals tagged by a project that can originate from any receiver in the entire Network
- 'external partners' which is a report with suggested matches to the mystery-tag layers provided by non-Node partner networks. Summary detection information, including a count of the number of potential matches per project is provided. These matches are meant as a starting point for gaining information from non-Node telemetry networks. Researchers will have to contact those networks directly for more detailed information, and to register.
- 'sentinel-tagger' which contain the detections matched to test or transceiver tags deployed by a project, and detected by other projects

Detection Extract files are formatted for direct ingestion by analysis packages such as [*glatos*](https://github.com/ocean-tracking-network/glatos) and [*resonate*](https://gitlab.oceantrack.org/otndc/resonate).  


# Detections - Create Detection Extracts Nodebook

During the Push process, any new detection matches that are made are noted in the `obis.detection_extracts_list` table of your Node. These entries will have several pieces of useful information:
- `detection_extract`: this contains the project code, year, and type of extract that needs to be created
    * for example, `ABC,2022,t` will suggest that project ABC needs the extract `matched to animals 2022` (tracker format) created
- `git_issue_link`: the ticket in which these detection matches were impacted
- `push_date`: the date of the Push when this extract will have to be made

Using these fields, the `detections-create detection extracts` Nodebook can determine which extracts need to be created for each push.
**As of December 2024, please ensure you are on the `main` branch of ipython utilities before running this Nodebook**

To switch branches in Git, please follow the instructions on the Wiki page '[Changing branches of ipython-utilities](https://gitlab.oceantrack.org/otn-partner-nodes/ipython-utilities/-/wikis/updating-notebooks-after-bugfixes-and-new-features#changing-branches-of-ipython-utilities)'

### Imports cell

This section will be common for most Nodebooks: it is a cell at the top of the notebook where you will import any required packages and functions to use throughout the notebook. It must be run first, every time.

There are **no** values here which need to be edited.

### User Inputs Database Connection

1. `outputdir = 'C:/Users/path/to/detection extracts/folder/'`
	* Within the quotes, please paste a filepath to the folder in which you'd like to save all the Detection Extracts.
1. `engine = get_engine()`
	* Within the open brackets you need to open quotations and paste the path to your database `.kdbx` file which contains your login credentials.
		* On MacOS computers, you can usually find and copy the path to your database `.kdbx` file by right-clicking on the file and holding down the "option" key.
		On Windows, we recommend using the installed software Path Copy Copy, so you can copy a unix-style path by right-clicking.
	* The path should look like `engine = get_engine(‘C:/Users/username/Desktop/Auth files/database_conn_string.kdbx’)`.

Once you have added your information, you can run the cell. Successful login is indicated with the following output:

~~~
Auth password:········
Connection Notes: None
Database connection established
Connection Type:postgresql Host:db.your.org Database:your_db User:node_admin Node: Node
Testing dblink connections:
	saf-on-fact: DBLink established on user@fact.secoora.org:5002 - Node: FACT
	saf-on-migramar: DBLink established on user@db.load.oceantrack.org:5432 - Node: MIGRAMAR
	saf-on-nep: DBLink established on user@db.load.oceantrack.org:5432 - Node: NEP
	saf-on-otn: DBLink established on user@db.load.oceantrack.org:5432 - Node: OTN
	saf-on-act: DBLink established on user@matos.asascience.com:5432 - Node: ACT
	saf-on-pirat: DBLink established on user@161.35.98.36:5432 - Node: PIRAT
	saf-on-path: DBLink established on user@fishdb.wfcb.ucdavis.edu:5432 - Node: PATH
~~~
{: .language-bash}

You may note that there are multiple DB links required here: this is so that you will be able to include detection matches from all the Nodes. If your `.kdbx` file doesn't include any of your DB link accounts, reach out to OTNDC to help set it up for you. 

### Detection Extract Selection

There are two options for selecting which Detection Extracts to create:

1. The manual entry cell. Here you can paste a list of extracts in this format (one per line):
    * project code (capitals), year, type
2. The cell to query the `obis.detection_extracts_list` table. This is the preferred method.
    * enter the current Push date like `push_date = 'YYYY-MM-DD'`

Once you have a list of the Detection Extracts to create, you can move on. The next cell will create a list of all the extracts that were just created, which you can use for your own records. It will save in your `ipython-utilities` folder.

### Create Detection Extracts

This cell will begin creating the identified detection extracts, one by one. You will be able to see a summary of the matched projects for each extract. Please wait for them all to complete - indicated by a <span style="color: green;">green</span> checkmark and a summary of the time it took to complete the extract.

**The following section is relevant to Nodes who use Plone as their document management system**

> ### Uploading Extracts to Plone
>
> First the Nodebook will print a list of all the extracts that need to be uploaded. It should match the list of those just created.
>
> Next, you will need to connect to Plone using a `.auth` file. The format will be like this: `plone_auth_path = r'C:/path/to/Plone.auth'`. Success will be indicated with this message:
>
> ~~~
> Plone authorization was successful.
> Connected to 'https://members.oceantrack.org' as 'USER'
> ~~~
> {: .language-plaintext .example}
>
> Now the Nodebook will upload all the Detection Extracts into their relevant folders on Plone.
>
> Please wait for them all to complete - indicated by a <span style="color: green;">green</span> checkmark and a summary of the time it took to complete the extract.
>

### Emailing Researchers - Using Contacts Table

This section of the notebook relies on the `obis.detection_extracts_list` table, the current Push date, and the project and contact relations currently in each Node to create a single email per contact advising on all the updated data files from the current data push for their projects. This step should be done once all detection extracts are created and posted to the project repositories. This step should only be completed once, as repeating it may result in unnecessary emails being sent to researchers

The first step of this section is to connect to the node database, if this has not already been done in the Nodebook.

Next the push date needs to be inputted, this needs to match the push date in the `obis.detection_extracts_list` table.

The next cell is run without edits, collecting the detection extracts for this push and displaying them. 

The following cell is for gathering the contacts for those projects on the extract list.

![Contact Filtering](../fig/perPI_contact_filtering.png)

You will then be able to print out your current email template. If necessary, you can edit the template by changing the `det_extracts_emailSpecial_perPI.j2 ` template, or the one specific to your node, in the `templates` subfolder of `ipython-utilities`, and changing the filepath to be `email_template = 'templates/det_extracts_emailSpecial_perPI.j2'`, then re-running.

Next you need to supply a `.auth` file for an email account. The format will be like: `email_auth_path = r'C:/path/to/email.auth'`. Success will be indicated with this message:
~~~
Email auth is set:
 user= otndc@dal.ca
 host= smtp.office365.com
 cc= otndc@dal.ca
 port= XXX
~~~
{: .language-plaintext .example}

The next cell will allow for changes to the email _subject_, the _from_ field, and the email delay before a retry. This is also where a test email can be displayed. Change `send_email = False` to `send_email = True` in order to actually send the emails you have constructed. 

The last cell of the section sends the emails that you have constructed.

 --------------------------------------
**The following section is relevant to Nodes who use Plone as their document management system**
> ### Emailing Researchers - Plone (This method will be considered obsolete once the database contact method is fully adopted)
>
> Using the Plone users system, its possible to identify which researchers require an email notification.
> First you need to supply a `.auth` file for an email account. The format will be like this: `email_auth_path = r'C:/path/to/email.auth'`. Success will be indicated with this message:
> ~~~
> Email auth is set:
>  user= otndc@dal.ca
>  host= smtp.office365.com
>  cc= otndc@dal.ca
>  port= XXX
> ~~~
> {: .language-plaintext .example}
> Upon successful login, you will be able to print out your current email template. If it is not adequate, you can edit the template by changing the `det_extracts_emailSpecial.j2` template in the `templates` subfolder of `ipython-utilities`, and changing the filepath to be `email_template = 'templates/det_extracts_emailSpecial.j2'`, then re-running.
>
> Finally, this stage will send the emails. Ensure that `date = 'YYYY-MM-DD'` for the date you **uploaded** the extracts to Plone. This is how the Nodebook will determine which links to include in the email template.
> First: set `send_mail = False`. Run the cell, select the projects of interest and `Simulate Sending Emails`.
> If you are pleased with the output, you can then change `send_mail = True` and re-run. Choose `Send Emails` and they will be sent.
 --------------------------------------

### Emailing Researchers - Manual

If you are not using the Plone system for sending emails, you can use the `manual` email tool.

You will first enter the collectioncode which has the new Detection Extract file requiring notification: `cntct_schema = 'schema'`. Please edit to include the project code, in lowercase, between the quotation marks.

An interactive menu will then appear, listing all the contacts associated with the project. You can select each of those you'd like to email.

The following cell will print out the resulting contact list.

Next, you will be able to review the email template. Required input includes:
- `email_auth_path = '/path/to/email.auth'`: please paste the filepath to your email `.auth` between the quotes.
- `template = './emailtools/templates/email_researcher.html'` : you can select the template you'd like to use. If the ones provided are not adequate, you can edit the template by changing the `email_researcher.html` template by navigating from the `ipython-utilities` main folder to `emailtools` then into the `templates` folder. Save your edited file and re-run

If the email preview is acceptable, you may run the final cell in this section which will send the emails.

### Update Extract Table

Once all extracts are made, uploaded to your file management system and emails have been sent to researchers, the final step is to ensure we mark in the `obis.detection_extracts_list` table that we have completed these tasks.

Please enter `current_push_date = 'yyyy-mm-dd'` : the date of the Push when these extracts have been made.

Then, an interactive dataframe will appear. This dataframe will allow you to check off the extracts as `completed` based on those you were able to successfully create.

Now you're done with Detection Extracts until next Push!

{% include links.md %}

