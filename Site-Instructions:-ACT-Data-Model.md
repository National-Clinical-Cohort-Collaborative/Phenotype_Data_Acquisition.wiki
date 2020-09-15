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

Last updated 9/15/2020

The following documentation is intended for sites that plan to use the ACT Ontology Version 2.0.1 (CDM) to transmit covid patient data to N3C.

The most important thing to know: **We are here to help!** If you need support during any part of the phenotyping, data extraction, or data submission process, please put in a GitHub Issue. We are committed to responding to these issues within one business day.

## Contents
* [Governance Prerequisites](#governance)
* [Technical Requirements and Recommendations](#tech_req)
* [Data Submission Process Overview](#data_submission)
    * [Preferred Approach 1: Python Exporter](#preferred1)
    * [Preferred Approach 2: R Exporter](#preferred2)
    * [Alternative Approach: SQL Scripts](#alternative)
	* [The Manifest Table](#manifest)
	* [Examples](#examples)
* [Using a Local Phenotype](#local_phenotype)


## Governance Prerequisites for Running Data Scripts <a name="governance"></a>

Before running these scripts and transmitting data, ensure that the following steps have been taken at your site:



1. A Data Transfer Agreement (DTA) has been fully executed between your site and NCATS.
2. An IRB has been submitted and approved at your site. Your site may choose to rely on the approved Johns Hopkins IRB for N3C or submit for local IRB approval.


## Technical Requirements and Recommendations prior to Running Data Scripts <a name="tech_req"></a>

In order for our scripts to run properly, the person running them will need enough access to your CDM database to issue a CREATE TABLE statement. If this is not possible at your site, please put in a GitHub Issue, and we will assist.

**_1. Load non-LOINC-coded COVID-related labs, if not already doing so._**

In order to provide the richest data to N3C, we highly recommend loading at least a subset of non-LOINC-coded labs into your CDM database, if you are not already. If you are not able to load _all_ non-LOINC-coded labs, the minimum set to load are non-LOINC-coded COVID-related tests.

**_2. Load COVID-related labs with qualitative results, if not already doing so._**

We also highly recommend loading at least a subset of labs with qualitative results into your CDM database, if you are not already. If you are not able to load _all_ labs with qualitative results, the minimum set to load are COVID-related tests (which will generally have qualitative results). If you are not able to map your qualitative results to the ACT COVID CONCEPT_CDs, it is okay to leave this blank and just include the raw data in OBSERVATION_FACT.TVAL_CHAR. ACT has provided guidance on mapping COVID qualitative results, available in https://github.com/shyamvis/covid-phenotyping/blob/master/codes.md

**_3. Load the PATIENT_DIMENSION.ZIP_CD field, if not already doing so._**

N3C is designed to accept a HIPAA limited dataset, which can include 5-digit ZIPs, city, or state. If you are not already loading patient ZIPs (and/or city/state) into PATIENT_DIMENSION.ZIP_CD, we recommend at least loading the most current ZIP (and/or city/state) for patients in the datamart (not worrying about the history).

**4. _Refresh the N3C subset of your CDM weekly._**

Ideally, sites will transmit data to N3C once per week. It is not necessary to refresh your entire CDM that often, if you are able to limit the refresh to the N3C subset. If your site is participating in ACT COVID-specific datamart initiative (and are frequently refreshing that subset), it will work just fine to run N3C scripts in that environment.

If this rate of refresh is not feasible for your site, we will happily work with you on that--please contact us.

## Data Submission Process Overview <a name="data_submission"></a>

The following is the process for submitting data to N3C. Sites may choose from two approaches: 

*	**Preferred Approach**: All sites are strongly encouraged to use the Python or R Exporter found in the Exporters folder. (The R Exporter is called the "OMOPExporter", but don't worry, you can use it with other data models.) This will ensure uniform data exports, which is critical to the data harmonization process. 
*	**Alternative Approach**: Alternatively, sites may run the phenotype and extract SQL independent of the Python Exporter script. If your site chooses this option, please closely review and follow the export specifications outlined in this documentation.

_If you are interested in using the Python or R Exporter but need support, let us know by submitting a GitHub Issue or ask us during our twice weekly office hours ([See N3C Calendar](https://covid.cd2h.org/N3C_calendar)). We are happy to help get you set up._

**_Important Notes_**

Phenotype and extract scripts may change over time--we will send out communications when a change has been made that will require you to update the scripts you’re using.

Each time you run the scripts, you will re-run the entire cohort, and export all the data for the whole cohort back to 1/1/2018 (a full truncate and reload). That is to say, we will not do incremental loads, where you’re only loading records that have changed since the prior run.

PATIENT_NUM must remain consistently associated with the same patient over time and across refreshes. 

If your CDM contains any HIPAA identifiers except dates and zip code, please remove or obfuscate them prior to transmitting data. For example, if PATIENT_NUM is populated with an identifier, replace it with an encrypted ID. Additionally, if you use National Provider Identifier (NPI) to populate OBSERVATION_FACT.PROVIDER_ID, replace it with a non-public ID.  

### Preferred Approach: Python Exporter <a name="preferred1"></a>

Please attempt to run the Python Exporter "as is", only modifying as described in the readme or this documentation. If you experience an error when running the Python Exporter, please submit a GitHub Issue before making any customizations. We will attempt to resolve issues centrally, in order to ensure consistency across sites. 

The Python Exporter will: 
1. Run phenotype script.
2. Run extract script, one at a time. 
3. Extract results to individual files using our directory structure, naming conventions, file format. 
	
	Note: The file "EXTRACT_VALIDATION" _should_ be empty. This means you do not have duplicate primary keys. If it is not empty, this means you have duplicate primary keys that should be investigated.
4. Zip extract. 
5. SFTP extract to N3C. (Connection information will be provided by NCATS.)

**ACT-specific prerequisite to complete BEFORE you run the exporter:**

If you open your extract SQL (see step #3 below), you will see the N3C_VOCAB_MAP table script. This table requires some adjustment on your part before you use it with our exporters. This table is necessary because of the fact that some ACT sites use their own prefixes before certain concepts rather than the ones ACT expects by default (e.g., UNC uses "MDCTN:" instead of "RXNORM:" before medication concepts). Filling in this table allows our scripts to map from your local prefixes to the defaults.

Sites need to confirm that the values in “local_prefix” match with what is being used in the CONCEPT_CD for your facts in OBSERVATION_FACT. If you are using the default prefixes from ACT, no changes are required. If you are using any local prefixes, they must be included in this table or the facts for that domain will not be selected correctly. 

**Preparing to run the Python Exporter.**
1. If not already installed, please download and install the latest version of Python (3.0 or higher).
2. In this GitHub repository, navigate to the PhenotypeScripts folder and download or copy the ACT phenotype script with _your_ RDBMS’s name in the filename. (E.g., if I use Oracle for my CDM, I would download “N3C_phenotype_act_oracle.sql”)
3. Review and complete steps to define how "positive" COVID lab results appear in your data. See as [Defining a "Positive" COVID Lab](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/wiki/Defining-a-%22Positive%22-COVID-Lab) for instructions. 
4. In this GitHub repository, navigate to the ExtractScripts folder and download or copy the extract script with _your_ RDBMS’s name in the filename. This file contains individual SQL statements to extract the desired fields from each of the relevant tables.
5. In this GitHub repository, navigate to the Exporters folder and download or copy the PythonExporter. Please review the PythonExporter readme for further instructions.

### Preferred Approach 2: R Exporter <a name="preferred2"></a>

Please attempt to run the R Exporter "as is", only modifying as described in the readme or this documentation. If you experience an error when running the R Exporter, please submit a GitHub Issue before making any customizations. We will attempt to resolve issues centrally, in order to ensure consistency across sites. 

The R Exporter will: 
1. Run phenotype script.
2. Run extract script, one at a time. 
3. Extract results to individual files using our directory structure, naming conventions, file format. 
	
	Note: The file "EXTRACT_VALIDATION" _should_ be empty. This means you do not have duplicate primary keys. If it is not empty, this means you have duplicate primary keys that should be investigated.
4. Zip extract. 

At this time, the R exporter does not automatically SFTP your output to NCATS--you will need to manually transmit the data. We hope to change this in an upcoming version. Regardless, connection information will be provided by NCATS.

**ACT-specific prerequisite to complete BEFORE you run the exporter:**

If you open your extract SQL (see step #3 below), you will see the N3C_VOCAB_MAP table script. This table requires some adjustment on your part before you use it with our exporters. This table is necessary because of the fact that some ACT sites use their own prefixes before certain concepts rather than the ones ACT expects by default (e.g., UNC uses "MDCTN:" instead of "RXNORM:" before medication concepts). Filling in this table allows our scripts to map from your local prefixes to the defaults.

Sites need to confirm that the values in “local_prefix” match with what is being used in the CONCEPT_CD for your facts in OBSERVATION_FACT. If you are using the default prefixes from ACT, no changes are required. If you are using any local prefixes, they must be included in this table or the facts for that domain will not be selected correctly.

**Preparing to run the R Exporter.** 
1. If not already installed, please download and install the latest version of R and/or RStudio.
2. In this GitHub repository, navigate to the PhenotypeScripts folder and download or copy the ACT phenotype script with _your_ RDBMS’s name in the filename. (E.g., if I use Oracle for my CDM, I would download “N3C_phenotype_act_oracle.sql”)
3. Review and complete steps to define how "positive" COVID lab results appear in your data. See as [Defining a "Positive" COVID Lab](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/wiki/Defining-a-%22Positive%22-COVID-Lab) for instructions. 
4. In this GitHub repository, navigate to the ExtractScripts folder and download or copy the extract script with _your_ RDBMS’s name in the filename. This file contains individual SQL statements to extract the desired fields from each of the relevant tables.
5. In this GitHub repository, navigate to the Exporters folder and download or copy the OMOPExporter. Please review the OMOPExporter readme for further instructions.

### Alternative Approach: SQL Scripts <a name="alternative"></a>

Before running the SQL scripts, please closely review the following documentation. It is important for all sites using the raw SQL to closely review and follow structure and formatting requirements outlined here. If you have any questions, please submit a GitHub Issue.

Please attempt to run the SQL scripts "as is", only modifying as described in this documentation. If you experience an error when running the SQL scripts, please submit a GitHub Issue before making any customizations. We will attempt to resolve issues centrally, in order to support consistency across sites. 

**ACT-specific prerequisite to complete BEFORE you run the scripts:**

If you open your extract SQL (see step #3 below), you will see the N3C_VOCAB_MAP table script. This table requires some adjustment on your part before you run it. This table is necessary because of the fact that some ACT sites use their own prefixes before certain concepts rather than the ones ACT expects by default (e.g., UNC uses "MDCTN:" instead of "RXNORM:" before medication concepts). Filling in this table allows our scripts to map from your local prefixes to the defaults.

Sites need to confirm that the values in “local_prefix” match with what is being used in the CONCEPT_CD for your facts in OBSERVATION_FACT. If you are using the default prefixes from ACT, no changes are required. If you are using any local prefixes, they must be included in this table or the facts for that domain will not be selected correctly. 

**Steps to run the SQL scripts:** 
1. In this GitHub repository, navigate to the PhenotypeScripts folder and download or copy the ACT phenotype script with _your_ RDBMS’s name in the filename. (E.g., if I use Oracle for my CDM, I would download “N3C_phenotype_act_oracle.sql”)
    *   **Note**: If your site plans to use a local covid phenotype for N3C instead of the N3C phenotype code you can skip this step. Skim down to “If you’re using a local phenotype” in this document for further instructions.
2. Review and complete steps to define how "positive" COVID lab results appear in your data. See as [Defining a "Positive" COVID Lab](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/wiki/Defining-a-%22Positive%22-COVID-Lab) for instructions. 
3. Run the phenotype code in your CDM. The result will be a new table called N3C_COHORT. (You may need to drop the existing N3C_COHORT table first, if you already have one from a prior run.)
4. Back in GitHub, navigate to the ExtractScripts folder and download or copy the extract script with _your_ RDBMS’s name in the filename. This file contains individual SQL statements to extract the desired fields from each of the relevant tables.
    *   **Note**: Please do not replace these scripts by just running a “SELECT *” on the relevant tables. Our scripts drop certain fields, transform others, and may update over time.
5. Before you run the extract script, you will need to make the following adjustments: 
	* Adjust the SQL for the MANIFEST table to fit your site. (See “The Manifest Table” section below for details.) This includes adding your site name, contact information, CDM information, etc. 
	* Replace @cdmDatabaseSchema and @resultsDatabaseSchema with your local schema details. 
6. Review the following formatting requirements for the extract. It is imperative that the extract follows these specifications **exactly** to support the harmonization process.A sample of the expected format can be found at the end of this document.
    *   The first row should contain the names of the column headers. 
    *   All data, regardless of data type, should be enclosed in double quotes.
    *   The output of each statement is exported to individual pipe-delimited (“|”) CSV files. 
    *   Required file names for each extract file can be found in the "OUTPUT_FILE" tag in the comment above the corresponding SQL statement. For example, the extract file for visit_dimension should be  VISIT_DIMENSION.csv, and the extract file for the MANIFEST table should be MANIFEST.csv. 
7. Create directory structure as follows: 
	*	Name directory as follows: SITE_CDM_yyyymmdd (Ex: UNC_ACT_20200504).
	*	Create subdirectory entitled "DATAFILES". 
8. Run the extract scripts one at a time, dumping the output of each statement into individual pipe-delimited ("|") CSV files, into the appropriate location in the directory. The following extracts should be exported to the root level: DATA_COUNTS, MANIFEST, ACT_STANDARD2LOCAL_CODE_MAP, N3C_VOCAB_MAP, and EXTRACT_VALIDATION. All other extracted tables should be placed within a subdirectory called "DATAFILES."

	Note: The file "EXTRACT_VALIDATION" _should_ be empty. This means you do not have duplicate primary keys. If it is not empty, this means you have duplicate primary keys that should be investigated.

9.  Once all extracts are complete, zip up their containing folder. Name the folder with the following convention: SITE_CDM_yyyymmdd.zip (Ex: UNC_ACT_20200504.zip).
10. SFTP the zip file to the destination server. Connection information will be provided by NCATS.


### The Manifest Table <a name="manifest"></a>

With each data payload, we need a table containing information about the sending site, as well as some metadata about the extract. The table below defines the fields we are requesting that each site provide.

Please edit the SQL in the extract script to fill in the necessary data for your site before running the extract. For many of the fields, you’ll be able to submit the same information each time. Other fields should be able to be updated dynamically. 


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
   <td>VOCABULARY_VERSION
   </td>
   <td>Leave null, only applies to OMOP
   </td>
   <td>null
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


### Examples <a name="examples"></a>

**Example of Required Directory Structure**

**_Parent Directory_**

![Screenshot of Example Parent Directory](https://imgur.com/XrXcPfK.png)


**_Sub-Directory_**

![Screenshot of Example Sub-Directory](https://imgur.com/LIwkcHI.png)


**Example of Required File Format for Submission: OBSERVATION_FACT table, 4 rows of data**

```
"ENCOUNTER_NUM"|"PATIENT_NUM"|"CONCEPT_CD"|"PROVIDER_ID"|"START_DATE"|"END_DATE"|"MODIFIER_CD"|"INSTANCE_NUM"|"VALTYPE_CD"|"LOCATION_CD"|"TVAL_CHAR"|"NVAL_NUM"|"VALUEFLAG_CD"|"UNITS_CD"|"UPDATE_DATE"|"DOWNLOAD_DATE"|"IMPORT_DATE"|"SOURCESYSTEM_CD"|"UPLOAD_ID"
4004424|4987|"CPT4:45380"|""|"2010-04-28 15:00:00"||"@"|"1"|"T"|"HOSP1"|""|""|""|""|"2020-05-08 12:00:00"|"2020-05-08 12:00:00"|"2020-05-08 12:00:00"|"EDW"|"20180612"
3931399|9203|"CPT4:58563"|""|"2016-05-10 12:00:00"||"@"|"1"|"T"|"HOSP2"|""|""|""|""|"2020-05-08 12:00:00"|"2020-05-08 12:00:00"|"2020-05-08 12:00:00"|"EDW"|"20180612"
3931399|9203|"CPT4:11200"|""|"2016-05-10 15:00:00"||"@"|"1"|"T"|"HOSP2"|""|""|""|""|"2020-05-08 12:00:00"|"2020-05-08 12:00:00"|"2020-05-08 12:00:00"|"EDW"|"20180612"
3931357|9203|"CPT4:43239"|""|"2014-06-12 15:00:00"|"2014-06-13 11:00:00"|"@"|"1"|"T"|"HOSP1"|""|""|""|""|"2020-05-08 12:00:00"|"2020-05-08 12:00:00"|"2020-05-08 12:00:00"|"EDW"|"20180612"
```
## Using a Local Phenotype <a name="local_phenotype"></a>

We recognize that some sites are already supporting COVID datamarts based on local phenotypes. We want to work with these sites to allow them to contribute data to N3C while also supporting the data consistency and transparency N3C strives for. If your site plans to use a local phenotype, please submit a GitHub Issue to let us know or talk to us about it during Office Hours. After we learn more about your local phenotype, we can advise how to proceed. 