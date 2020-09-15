<!-----
NEW: Your output is on the clipboard!

NEW: Check the "Supress top comment" to remove this info from the output.

Conversion time: 1.336 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β23
* Mon May 11 2020 09:12:42 GMT-0700 (PDT)
* Source doc: Site Instructions: TriNetX Data Model
* Tables are currently converted to HTML tables.
----->


**Site Instructions: TriNetX Data Model**

Last updated 9/15/2020

The following documentation is intended for sites that plan to use TriNetX to transmit COVID-19 patient data to N3C.

The most important thing to know: **We are here to help!** If you need support from the N3C team during any part of the phenotyping, data extraction, or data submission process, please put in a GitHub Issue. We are committed to responding to these issues within one business day.

## Contents
* [Governance Prerequisites](#governance)
* [Technical Requirements and Recommendations](#tech_req)
* [Data Submission Process Overview](#data_submission)
	* [The Manifest Table](#manifest)
* [Using a Local Phenotype](#local_phenotype)


## Governance Prerequisites for Running Data Scripts <a name="governance"></a>

Before running these scripts and transmitting data, ensure that the following steps have been taken at your site:



1. A Data Transfer Agreement (DTA) has been fully executed between your site and NCATS.
2. An IRB has been submitted and approved at your site. Your site may choose to rely on the approved Johns Hopkins IRB for N3C or submit for local IRB approval.

## Technical Requirements and Recommendations prior to Running Data Scripts <a name="tech_req"></a>

Your TriNetX representative will execute Phenotyping and Extraction scripts on your behalf and make the data available for you to download from the TriNetX appliance. If you have issues with the process, please contact us via e-mail at [N3C@trinetx.com](mailto:N3C@trinetx.com) and we will assist.

**_1. Load non-LOINC-coded COVID-related labs, if not already doing so._**

In order to provide the richest data to N3C, we highly recommend making at least a subset of non-LOINC-coded labs available to TriNetX, if you are not already. If you are not able to load _all_ non-LOINC-coded labs, the minimum set to load are non-LOINC-coded COVID-related tests.

**_2. Load COVID-related labs with qualitative results, if not already doing so._**

We also highly recommend making at least a subset of labs with qualitative results available to TriNetX, if you are not already. If you are not able to load _all_ labs with qualitative results, the minimum set to load are COVID-related tests (which will generally have qualitative results). If you are not able to map your qualitative results to LOINC, it is okay to just provide the raw data with local codes. 

**_3. Load actual dates (birth, death, service) and 5-digit ZIP codes, if not already doing so._**

N3C is designed to accept a HIPAA limited dataset, which can include actual (not shifted) dates and 5-digit ZIPs, city, or state. If you are shifting your dates or are not already making patient ZIPs (and/or city/state) available to TriNetX, we recommend loading actual dates and providing at least the most current ZIP (and/or city/state) for your patients (not worrying about the history).

**4. _Refresh the N3C subset of your data weekly._**

Ideally, sites will transmit data to N3C once per week. It is not necessary to refresh the entirety of your data that often, if you are able to limit the refresh to the N3C subset. 

If this rate of refresh is not feasible for your site, we will happily work with you on that--please contact us.
## Data Submission Process Overview <a name="data_submission"></a>

The following is the process for submitting data to N3C. 



1. Your TriNetX representative will execute the latest version of Phenotype and Extract scripts, generate the necessary CSV files, and prepare the zip archive compliant with N3C requirements onboard the TriNetX appliance on your behalf.
2. Before the Extract script is executed, you will discuss the content of the MANIFEST table with your TriNetX representative to ensure it fits your site. (See “The Manifest Table” section below for details.)
3. You will download the zip archive from the “download” folder on the TriNetX appliance via SSH/rsync. Please contact your TriNetX representative by e-mail at [N3C@trinetx.com](mailto:N3C@trinetx.com) if you have any issues with accessing this folder.
4. SFTP the zip file to the destination server. Connection information will be provided by NCATS.

**Important Notes**

Phenotype and extract scripts may change over time--we will send out communications when a change has been made that will require your TriNetX representative to update the scripts being used. TriNetX will be monitoring these communications and will be making the necessary adjustments.

Each time the scripts are executed, the entire patient cohort is generated, and all the data for the whole cohort is exported back to 1/1/2018 (a full truncate and reload). That is to say, we will not do incremental loads, where you’re only loading records that have changed since the prior run.

Your patient IDs must remain consistently associated with the same patient over time and across refreshes. 

If your data contains any HIPAA identifiers except dates and zip code, please remove or obfuscate them prior to transmitting data. For example, a synthetic identifier should be used for patient ID. Additionally, if you use National Provider Identifier (NPI) to populate provider ID, replace it with a non-public ID.  

### The Manifest Table <a name="manifest"></a>

With each data payload, we need a table containing information about the sending site, as well as some metadata about the extract. The table below defines the fields we are requesting that each site provide.


<table>
  <tr>
   <td><strong>Field name</strong>
   </td>
   <td><strong>Definition</strong>
   </td>
   <td><strong>Sample value</strong>
   </td>
   <td><strong>Static or changing</strong>
   </td>
  </tr>
  <tr>
   <td>SITE_ABBREV
   </td>
   <td>Unique abbreviation for your site; will be provided by N3C
   </td>
   <td>“UNC”
   </td>
   <td>Static
   </td>
  </tr>
   <tr>
   <td>SITE_NAME
   </td>
   <td>Full name of your site
   </td>
   <td>“University of North Carolina at Chapel Hill”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>CONTACT_NAME
   </td>
   <td>Full name of N3C technical contact at your site 
   </td>
   <td>“Jane Doe”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>CONTACT_EMAIL
   </td>
   <td>Email address of N3C technical contact at your site
   </td>
   <td>“jane_doe@unc.edu”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>CDM_NAME
   </td>
   <td>Choose one: OMOP | PCORNET | ACT | TRINETX
   </td>
   <td>“TRINETX”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>CDM_VERSION
   </td>
   <td>Numbered version of your chosen CDM
   </td>
   <td>“N/A”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>N3C_PHENOTYPE_YN
   </td>
   <td>Enter Y if you are using the N3C phenotype code to define your cohort; enter N if you are using a local definition
   </td>
   <td>“Y”
   </td>
   <td>Static
   </td>
  </tr>
<tr>
   <td>N3C_PHENOTYPE_VERSION
   </td>
   <td>Numbered version of phenotype. (Change to “NA” if not using the N3C phenotype)
   </td>
   <td>“1.6”
   </td>
   <td>Automatically populated from phenotype code
   </td>
  </tr>
  <tr>
   <td>SHIFT_DATE_YN
   </td>
   <td>Enter Y if your site is shifting dates prior to submission, otherwise enter N. Note: Date shifting is <b>not</b> required and, indeed, it is preferred for sites <b>not</b> to date shift prior to submission. 
   </td>
   <td>“Y”
   </td>
   <td> Static 
   </td>
  </tr>
  <tr>
   <td>MAX_NUM_SHIFT_DAYS
   </td>
   <td>The maximum number of days that you are shifting dates. Write Unknown if you do not know and NA if you do not shift dates.
   </td>
   <td>“30”
   </td>
   <td> Static
   </td>
  </tr>
  <tr>
   <td>RUN_DATE
   </td>
   <td>Date the current extract was run.
   </td>
   <td>“2020-05-05”
   </td>
   <td>Changing (use SYSDATE)
   </td>
  </tr>
  <tr>
   <td>UPDATE_DATE
   </td>
   <td>Date for which the data in this extract is current (i.e., the maximum date present in your dataset) 
   </td>
   <td>“2020-05-04”
   </td>
   <td>Changing (use SYSDATE - # days latency at your site)
   </td>
  </tr>
  <tr>
   <td>NEXT_SUBMISSION_DATE
   </td>
   <td>Date on which you will submit your next extract
   </td>
   <td>“2020-05-07”
   </td>
   <td>Changing (use SYSDATE + # days between submissions)
   </td>
  </tr>
</table>


Please review the content of this table with your TriNetX representative to ensure the necessary data for your site is reflected in the script before running the extract. For many of the fields, you’ll be able to submit the same information each time. Other fields should be able to be updated dynamically. 

## Using a Local Phenotype <a name="local_phenotype"></a>

We recognize that some sites are already supporting COVID datamarts based on local phenotypes. We want to work with these sites to allow them to contribute data to N3C while also supporting the data consistency and transparency N3C strives for. If your site plans to use a local phenotype, please submit a GitHub Issue to let us know or talk to us about it during Office Hours. After we learn more about your local phenotype, we can advise how to proceed. 

