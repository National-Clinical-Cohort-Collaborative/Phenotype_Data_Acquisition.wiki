<!-----
NEW: Your output is on the clipboard!

NEW: Check the "Suppress top comment" option to remove this info from the output.

Conversion time: 1.782 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β24
* Thu May 14 2020 07:25:17 GMT-0700 (PDT)
* Source doc: Site Instructions: OMOP Data Model
* Tables are currently converted to HTML tables.
----->


**Site Instructions: OMOP Data Model**

Version: 1.3 (Last updated 5/28/2020)

The following documentation is intended for sites that plan to use the OMOP common data model (v 5.3.1) (CDM) to transmit covid patient data to N3C. If you are on v5.2, please reach out to confirm the small tweaks between these two versions.

The most important thing to know: **We are here to help!** If you need support during any part of the phenotyping, data extraction, or data submission process, please put in a GitHub Issue. We are committed to responding to these issues within one business day.

**Governance Prerequisites for Running Data Scripts**

Before running these scripts and transmitting data, ensure that the following steps have been taken at your site:



1. A Data Transfer Agreement (DTA) has been fully executed between your site and NCATS.
2. An IRB has been submitted and approved at your site, relying on the approved Johns Hopkins IRB for N3C.

**Technical Requirements and Recommendations prior to Running Data Scripts**

In order for our scripts to run properly, the person running them will need enough access to your CDM database to issue a CREATE TABLE statement. If this is not possible at your site, please put in a GitHub Issue, and we will assist.

**_1. Load non-LOINC-coded COVID-related labs, if not already doing so._**

In order to provide the richest data to N3C, we highly recommend loading at least a subset of non-LOINC-coded labs into your MEASUREMENT table, if you are not already. Where possible, these codes should be translated from SOURCE_CONCEPTS into STANDARD_CONCEPTs. If you are not able to load _all_ non-LOINC-coded labs, the minimum set to load are non-LOINC-coded COVID-related tests. 

**_2. Load COVID-related labs with qualitative results, if not already doing so._**

We also highly recommend loading at least a subset of labs with qualitative results into your MEASUREMENT table, if you are not already. If you are not able to load _all _labs with qualitative results, the minimum set to load are COVID-related tests (which will generally have qualitative results). Note that the phenotype utilizes VALUE_AS_CONCEPT fields to ascertain lab-confirmed diagnoses of COVID-19. For assistance loading data, consult the OHDSI community coding guidance issued here: [https://github.com/OHDSI/Covid-19/wiki/Release](https://github.com/OHDSI/Covid-19/wiki/Release). You may also reach out to the OHDSI EHR Working Group, who meet every Friday at 10AM EST ([https://forums.ohdsi.org/t/ehr-data-to-omop-cdm-work-group/5222/](https://forums.ohdsi.org/t/ehr-data-to-omop-cdm-work-group/5222/)), for additional guidance for newly released coding.

**_3. Load the LOCATION  table, if not already doing so._**

N3C is designed to accept a HIPAA limited dataset, which can include 5-digit ZIPs, city, or state. If you are not already loading patient ZIPs (and/or city/state) into LOCATION table, we recommend at least loading the most current ZIP (and/or city/state) for patients in the data mart (not worrying about the history).

**4. _Refresh the N3C subset of your CDM 2-3 times per week._**

Ideally, sites will transmit data to N3C 2-3 times per week. It is not necessary to refresh your entire CDM that often, if you are able to limit the refresh to the N3C subset. Your ETL team should utilize ATHENA to understand when new OMOP vocabulary mappings will be released. At a minimum, vocabularies should be updated at least once a month. While you may choose to update your CDM at a more frequent rate (such as nightly), it is okay to update the vocabularies on a less frequent basis. It is unlikely that the OMOP vocabulary will be updated more frequently than every other week. It is at the site's discretion on what the cadence. Failure to update OMOP vocabularies may result in missing concepts and underreporting of case counts.

If this rate of refresh is not feasible for your site, we will happily work with you on that--please contact us.

**5. _Ensure your ERA tables are populated._**

The OMOP CDM stores verbatim data from the source across various clinical domains, such as records for conditions, drugs, procedures, and measurements. In addition, to assist the analyst, the CDM also provides some derived tables, based on commonly used analytic procedures. For example, the [Condition_era](https://github.com/OHDSI/CommonDataModel/wiki/CONDITION_ERA) table is derived from the [Condition_occurrence](https://github.com/OHDSI/CommonDataModel/wiki/CONDITION_OCCURRENCE) table and both the [Drug_era](https://github.com/OHDSI/CommonDataModel/wiki/DRUG_ERA) and [Dose_era](https://github.com/OHDSI/CommonDataModel/wiki/DOSE_ERA) tables are derived from the [Drug_exposure](https://github.com/OHDSI/CommonDataModel/wiki/DRUG_EXPOSURE) table. An era is defined as a span of time when a patient is assumed to have a given condition or exposure to a particular active ingredient. For network research, such as the N3C Program, it is essential to populate ERA tables such that downstream analytical methods/tools can utilize this information (e.g. ERA tables are required for using [FeatureExtraction](https://github.com/OHDSI/FeatureExtraction)). It is suggested to run ERA scripts at the time of your latest ETL. If processing time is limited, you may choose to omit the Dose_era tables. The N3C Extract Scripts are written to consume ERA tables directly from the CDM holders. It is our belief that the derivation process should happen as close to the source as possible. If you need assistance populating your ERA tables, please reach out. There are [scripts available from the OHDSI community](https://github.com/OHDSI/CommonDataModel/tree/master/CodeExcerpts/DerivedTables). We appreciate your assistance in populating these tables for network studies.

**Data Submission Process Overview**

The following is the process for submitting data to N3C. 



1. In this GitHub repository, we have prepared a R library to: 1) run the phenotype code in your CDM. The result will be a new table called N3C_COHORT. (You may need to drop the existing N3C_COHORT table first, if you already have one from a prior run.) and  2) generate the ExtractScripts folder and download or copy the extract script with _your_ RDBMS’s name in the filename. This file contains individual SQL statements to extract the desired fields from each of the relevant tables. The benefit of this approach is that you do not have to translate the SQL for your local dialect of SQL. A function called [SqlRender](https://cran.r-project.org/web/packages/SqlRender/index.html) will do this for you.
2. To install the library, you can navigate to the [README.md](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/blob/master/Exporters/OMOPExporter/README.MD) instructions.
3. Note: you will need to adjust the SQL for the MANIFEST table to fit your site. This will require modifying the SQL statement before you `Build` the R library. (See “The Manifest Table” section below for details.) The extract scripts will generate one at a time, dumping the output of each statement to individual pipe-delimited (“|”) CSV files. A sample of the expected format can be found at the end of this document.
    *   The first row should contain the names of the column headers. 
    *   All data, regardless of data type, should be enclosed in double quotes.
    *   The naming convention for each extract file should be: {table name}.csv. (Ex: OBSERVATION_PERIOD.csv.) The exceptions are the MANIFEST table and the DATA_COUNTS table, which should use those table names in the file name.
    *   **Note:** We suggest scripting this step so that these extracts run automatically, to lessen the manual effort at your site. We have provided a Python script in the extract code folder that you can use for this purpose, but also feel free to use whatever local tools work best for you.
4. Once all extracts are complete, there will be a function in the R library to zip up their containing folder. Name the folder with the following convention: site_cdm_yyyymmdd.zip (Ex: TUFTS_OMOP_20200504.zip).
5. You may use the OhdsiSharing function to SFTP the zip file to the destination server. Connection information will be provided by NCATS.

**Important Notes**

Phenotype and extract scripts may change over time--we will send out communications when a change has been made that will require you to update the scripts you’re using.

Each time you run the scripts, you will re-run the entire cohort, and export all the data for the whole cohort back to 1/1/2018 (a full truncate and reload). That is to say, consistent with THEMIS conventions, we will not do incremental loads, where you’re only loading records that have changed since the prior run.

PERSON_ID must remain consistently associated with the same patient over time and across refreshes. 

If your CDM contains any HIPAA identifiers except dates and zip code, please remove or obfuscate them prior to transmitting data. For example, if PERSON_ID  is populated with an identifier, replace it with an encrypted ID. Additionally, if you use National Provider Identifier (NPI) to populate PROVIDERID, replace it with a non-public ID.  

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
   <td>“Tufts”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>SITE_NAME
   </td>
   <td>Full name of your site
   </td>
   <td>“Tufts University”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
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
   <td>“jane_doe@ohdsi.org”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>CDM_NAME
   </td>
   <td>Choose one: OMOP | PCORNET | ACT | TRINETX
   </td>
   <td>“OMOP”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>CDM_VERSION
   </td>
   <td>Numbered version of your chosen CDM
   </td>
   <td>“5.3.1”
   </td>
   <td>Static
   </td>
  </tr>
  <tr>
   <td>VOCABULARY_VERSION
   </td>
   <td>Version of OMOP vocabulary in use for this data pull.
   </td>
   <td>"v5.0 19-MAY-20"
   </td>
   <td>Will change if you update your vocabulary tables at your site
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
2. Directory structure: Extract files into a directory with the following naming convention: site_cdm_version, no punctuation_date (Ex: TUFTS_OMOP_531_0132020). Inside that directory, the DATA_COUNTS and MANIFEST extracts should be at the root level. All other extracted tables should be placed within a subdirectory called "DATAFILES." Zip up the parent directory and transmit!

**If you’re using a local phenotype…**

The OHDSI community suggests you begin with documenting your local phenotype definition using ATLAS. If you do not have a local ATLAS instance, you may utilize the public ATLAS (atlas-covid19.ohdsi.org) to access the latest vocabularies, inclusive of newly loaded LOINC codes. Through the use of a common framework like ATLAS, you can easily share a JSON specification of your phenotype algorithm and numerous forms of SQL which can be inventoried and cataloged in the N3C Phenotype Library for fully transparent, reproducible analyses. Your ATLAS definition should be run in your local SQL dialect such that a local phenotype script should end in creation of a N3C_COHORT table which can then be consumed by the Extract table and Python scripts.

**Sample Submission: OBSERVATION_PERIOD  table, 4 rows of data**


```
"OBSERVATAION_PERIOD_ID"|"PERSON_ID"|"OBSERVATION_PERIOD_START_DATE"|"OBSERVATION_PERIOD_END_DATE"|"PERIOD_TYPE_CONCEPT_ID"|
"1"|"1"|"2008-01-03"|"2010-11-05"|"44814722"|"2"|"2"|"2008-10-04"|"2010-11-01"|"44814722"|"3"|"3"|"2008-01-19"|"2010-10-10"|"44814722"|"4"|"4"|"2009-06-24"|"2010-08-10"|"44814722"|
