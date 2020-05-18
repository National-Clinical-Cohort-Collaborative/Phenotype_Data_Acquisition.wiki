<!-----
NEW: Your output is on the clipboard!

NEW: Check the "Supress top comment" to remove this info from the output.

Conversion time: 1.243 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β23
* Mon May 11 2020 10:10:23 GMT-0700 (PDT)
* Source doc: Site Instructions: ACT Data Model
* Tables are currently converted to HTML tables.
----->


**Site Instructions: ACT Data Model**

Version: 1.0 (Last updated 5/11/2020)

The following documentation is intended for sites that plan to use the ACT Ontology Version 2.0.1 (CDM) to transmit covid patient data to N3C.

The most important thing to know: **We are here to help!** If you need support during any part of the phenotyping, data extraction, or data submission process, please put in a GitHub Issue. We are committed to responding to these issues within one business day.

**Governance Prerequisites for Running Data Scripts**

Before running these scripts and transmitting data, ensure that the following steps have been taken at your site:



1. A Data Transfer Agreement (DTA) has been fully executed between your site and NCATS.
2. An IRB has been submitted and approved at your site, relying on the approved Johns Hopkins IRB for N3C.

**Technical Requirements and Recommendations prior to Running Data Scripts**

In order for our scripts to run properly, the person running them will need enough access to your CDM database to issue a CREATE TABLE statement. If this is not possible at your site, please put in a GitHub Issue, and we will assist.

**_1. Load non-LOINC-coded COVID-related labs, if not already doing so._**

In order to provide the richest data to N3C, we highly recommend loading at least a subset of non-LOINC-coded labs into your CDM database, if you are not already. If you are not able to load _all_ non-LOINC-coded labs, the minimum set to load are non-LOINC-coded COVID-related tests.

**_2. Load COVID-related labs with qualitative results, if not already doing so._**

We also highly recommend loading at least a subset of labs with qualitative results into your CDM database, if you are not already. If you are not able to load _all _labs with qualitative results, the minimum set to load are COVID-related tests (which will generally have qualitative results). If you are not able to map your qualitative results to the ACT COVID CONCEPT_CDs, it is okay to leave this blank and just include the raw data in OBSERVATION_FACT.TVAL_CHAR. ACT has provided guidance on mapping COVID qualitative results, available in https://github.com/shyamvis/covid-phenotyping/blob/master/codes.md

**_3. Load the PATIENT_DIMENSION.ZIP_CD field, if not already doing so._**

N3C is designed to accept a HIPAA limited dataset, which can include 5-digit ZIPs, city, or state. If you are not already loading patient ZIPs (and/or city/state) into PATIENT_DIMENSION.ZIP_CD, we recommend at least loading the most current ZIP (and/or city/state) for patients in the datamart (not worrying about the history).

**4. _Refresh the N3C subset of your CDM 2-3 times per week._**

Ideally, sites will transmit data to N3C 2-3 times per week. It is not necessary to refresh your entire CDM that often, if you are able to limit the refresh to the N3C subset. If your site is participating in ACT COVID-specific datamart initiative (and are frequently refreshing that subset), it will work just fine to run N3C scripts in that environment.

If this rate of refresh is not feasible for your site, we will happily work with you on that--please contact us.

**Data Submission Process Overview**

The following is the process for submitting data to N3C. 



1. In this GitHub repository, navigate to the PhenotypeScripts folder and download or copy the ACT phenotype script with _your_ RDBMS’s name in the filename. (E.g., if I use Oracle for my CDM, I would download “N3C_phenotype_VX_X_act_oracle.sql”)
    *   **Note**: If your site plans to use a local covid phenotype for N3C instead of the N3C phenotype code you can skip this step. Skim down to “If you’re using a local phenotype” in this document for further instructions.
2. Run the phenotype code in your CDM. The result will be a new table called N3C_COHORT. (You may need to drop the existing N3C_COHORT table first, if you already have one from a prior run.)
3. Back in GitHub, navigate to the ExtractScripts folder and download or copy the extract script with _your_ RDBMS’s name in the filename. This file contains individual SQL statements to extract the desired fields from each of the relevant tables.
    *   **Note**: Please do not replace these scripts by just running a “SELECT *” on the relevant tables. Our scripts drop certain fields, transform others, and may update over time.
4. Before you run the extract script, adjust the SQL for the MANIFEST table to fit your site. (See “The Manifest Table” section below for details.)
5. Run the extract scripts one at a time, dumping the output of each statement to individual pipe-delimited (“|”) CSV files. A sample of the expected format can be found at the end of this document.
    *   The first row should contain the names of the column headers. 
    *   All data, regardless of data type, should be enclosed in double quotes.
    *   The naming convention for each extract file should be: {table name}.csv. (Ex: PATIENT_DIMENSION.csv.) The exceptions are the MANIFEST table and the DATA_COUNTS table, which should use those table names in the file name.
    *   **Note:** We suggest scripting this step so that these extracts run automatically, to lessen the manual effort at your site. We have provided a Python script in the extract code folder that you can use for this purpose, but also feel free to use whatever local tools work best for you.
6. Once all extracts are complete, zip up their containing folder. Name the folder with the following convention: site_cdm_version_date.zip (Ex: unc_act_201_05042020.zip).
    *   **Note**: If you do not use our Python script to generate your extract, please review the exact file format specifications in the "File Specs" section below.
7. SFTP the zip file to the destination server. Connection information will be provided by NCATS.

**Important Notes**

Phenotype and extract scripts may change over time--we will send out communications when a change has been made that will require you to update the scripts you’re using.

Each time you run the scripts, you will re-run the entire cohort, and export all the data for the whole cohort back to 1/1/2018 (a full truncate and reload). That is to say, we will not do incremental loads, where you’re only loading records that have changed since the prior run.

PATIENT_NUM must remain consistently associated with the same patient over time and across refreshes. 

If your CDM contains any HIPAA identifiers except dates and zip code, please remove or obfuscate them prior to transmitting data. For example, if PATIENT_NUM is populated with an identifier, replace it with an encrypted ID. Additionally, if you use National Provider Identifier (NPI) to populate OBSERVATION_FACT.PROVIDER_ID, replace it with a non-public ID.  

**The Manifest Table**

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
   <td>“PCORNET”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>CDM_VERSION
   </td>
   <td>Numbered version of your chosen CDM
   </td>
   <td>“5.1”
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
   <td>If using the N3C phenotype, which numbered version was used for this run? (Enter “NA” if not using the N3C phenotype)
   </td>
   <td>“1.6”
   </td>
   <td>Generally static but may need occasional updating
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

Please edit the SQL in the extract script to fill in the necessary data for your site before running the extract. For many of the fields, you’ll be able to submit the same information each time. Other fields should be able to be updated dynamically. 

**File Specs**

If you are not using our Python extract script, you will need to ensure that your extracted files meet our specifications.
1. Data files: Each SQL statement in the extraction script has an "OUTPUT_FILE" tag in a comment above it. Please ensure your files use these file names. Files will be pipe-delimited, and all fields will be quoted with double-quotes, regardless of type. Ensure the first row of each file is a header row with the column names.
2. Directory structure: Extract files into a directory with the following naming convention: site_cdm_version, no punctuation_date (Ex: unc_act_201_05042020). Inside that directory, the DATA_COUNTS and MANIFEST extracts should be at the root level. All other extracted tables should be placed within a subdirectory called "DATAFILES." Zip up the parent directory and transmit!

**If you’re using a local phenotype…**

[GUIDANCE TO COME]

**Sample Submission: OBSERVATION_FACT table, 4 rows of data**


```
"ENCOUNTER_NUM","PATIENT_NUM","CONCEPT_CD","PROVIDER_ID","START_DATE","END_DATE","MODIFIER_CD","INSTANCE_NUM","VALTYPE_CD","LOCATION_CD","TVAL_CHAR","NVAL_NUM","VALUEFLAG_CD","UNITS_CD","UPDATE_DATE","DOWNLOAD_DATE","IMPORT_DATE","SOURCESYSTEM_CD","UPLOAD_ID"
4004424,4987,"CPT4:45380","","2010-04-28 15:00:00",,"@","1","T","HOSP1","","","","","2020-05-08 12:00:00","2020-05-08 12:00:00","2020-05-08 12:00:00","EDW","20180612"
3931399,9203,"CPT4:58563","","2016-05-10 12:00:00",,"@","1","T","HOSP2","","","","","2020-05-08 12:00:00","2020-05-08 12:00:00","2020-05-08 12:00:00","EDW","20180612"
3931399,9203,"CPT4:11200","","2016-05-10 15:00:00",,"@","1","T","HOSP2","","","","","2020-05-08 12:00:00","2020-05-08 12:00:00","2020-05-08 12:00:00","EDW","20180612"
3931357,9203,"CPT4:43239","","2014-06-12 15:00:00","2014-06-13 11:00:00","@","1","T","HOSP1","","","","","2020-05-08 12:00:00","2020-05-08 12:00:00","2020-05-08 12:00:00","EDW","20180612"
