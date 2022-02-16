In service of our goal to provide the richest possible dataset to support COVID-19 and long-COVID research, we are seeking sites willing to add new data elements to their common data models (and therefore N3C payloads). It is unlikely that you are supporting any of the below data elements already (though let us know if you are!); for this reason, we are providing guidance for extracting and mapping data elements and templates that you can use to store these data in your local CDMs, which will then flow through to your N3C payloads.

**So that we can process everyone’s payloads consistently, we ask that you use these design templates if you are going to provide these data elements.**

Have questions? Need to discuss how to apply this guidance at your site? Please reach out via the PASC Slack in the #data-enhancements channel.

## Contents
* [Overview](#overview)
* [Mapping SDOH Data](#mapping)
	* [Shared Community Mappings](#shared)
	* [Mapping SDOH to LOINC](#loinc)
	* [Example LOINC Question and Answer Mappings](#example)   
	* [Difficulty Finding Mappings?](#difficulty)
* [How should we structure the data?](#how)
	* [OMOP](#omop)
	* [PCORnet](#pcornet)
	* [i2b2/ACT](#act)
	* [TriNetX](#tri)

# Overview <a name="overview"></a>



**What are Social Determinants of Health?** 

Social determinants of health (SDOH) encompass a variety of non-medical factors that influence health outcomes.<sup><a href="https://www.who.int/health-topics/social-determinants-of-health">1</a></sup>

**Why is this important?**

Social determinants of health (SDOH), such as housing security, food security, and access to transportation, can impact an individual's susceptibility to disease and overall health outcomes. Patient-level SDOH data will allow us to explore these connections in the context of COVID-19 and long COVID. 

**What sites should implement this?**

Sites that routinely collect SDOH information from patients. Often this will be collected in an “SDOH module” and it may be EHR vendor-based or homegrown. 

**Scope and Description**

* SDOH-related questions and responses from patients collected in a standardized manner (often in an SDOH module). 
* Though there are many SDOH, we have focused on six for inclusion: financial resource strain, food insecurity, social connectedness, stress, transportation, and housing. Sites should submit data in all areas for which they have source data available. 
* Please retain raw/source values for SDOH questions and answers in the appropriate fields in your CDM. There may be a future need to include these data in the extract. Additional guidance will be provided if this happens. 
* This SDOH data enhancement does not include area-level variables, social history variables (e.g., alcohol use, drug use), nor demographic variables collected elsewhere (e.g., race, ethnicity).  

**Sourcing SDOH Data**

Adding SDOH data to your N3C payload will likely require modification to your ETL. Data should be sourced from your site’s version of a SDOH module. In Epic, for example, these are stored in flowsheets. You should not attempt to extrapolate from diagnosis or CPT codes to generate SDOH information. 


# Mapping SDOH Data <a name="mapping"></a>

In order to ensure usability in the N3C Enclave, SDOH variables must be mapped to standardized codes. Many SDOH collected in EHRs mirror standardized and well established tools, which, in turn, often have LOINC codes assigned. Therefore, LOINC will be our initial standardized codeset for SDOH. Detailed guidance is below. 


## Shared Community Mappings <a name="shared"></a>

We have created a [shared mappings spreadsheet](https://docs.google.com/spreadsheets/d/1hvBT-Kd2PqmyFcldlnBmJvQw8YMXsNdoLDNIuzGxJDM/edit?usp=sharing) for sites to reference and contribute to. At the time of publication, this spreadsheet is primarily driven by the Epic SDOH module. **As you identify additional mappings for other EHRs or homegrown SDOH modules, please add your mappings to this list.** Your additions will be important for downstream data harmonization.

We also ask that sites add to our list of Unmappable SDOH in this spreadsheet. This will allow us to identify areas that may require custom mappings. As we better understand the variation in SDOH across sites and limitations of mapping to LOINC, we will work with the community to develop custom, but consistent, codes if needed. 

If you have questions about mapping SDOH or are struggling to find appropriate matches for many of your site SDOH, please reach out via Slack. 


## Mapping SDOH to LOINC <a name="loinc"></a>

Source SDOH questions should be mapped to an exact or near exact match LOINC code. 

Source SDOH responses should be mapped to LOINC Answer codes. The selected LOINC Answer must be a valid answer for the LOINC Question code. Values such as “Patient Refused”, “Not Asked”, and similar values may be mapped to null or the flavor of null appropriate for the CDM you are using, if there is no valid LOINC answer. 

The most straightforward way to find valid LOINCs is to simply search for your local question on the [LOINC website](https://loinc.org/) or [Athena](https://athena.ohdsi.org/) tool. When checking for valid LOINC answers, be sure you are looking at the [full list of LOINC answers](https://loinc.org/answer-file/). 


## Example LOINC Question and Answer Mappings <a name="example"></a>

First, find a LOINC code match for the question in your source data. 


<table>
  <tr>
   <td><strong>Source Question Text</strong>
   </td>
   <td><strong>LOINC Code</strong>
   </td>
   <td><strong>LOINC Question Text </strong>
   </td>
   <td><strong>Acceptable Mapping</strong>
   </td>
  </tr>
  <tr>
   <td>How hard is it for you to pay for the very basics like food, housing, medical care, and heating
   </td>
   <td>76513-1
   </td>
   <td>How hard is it for you to pay for the very basics like food, housing, medical care, and heating
   </td>
   <td>YES
   </td>
  </tr>
  <tr>
   <td>Are you worried about losing your housing
   </td>
   <td>93033-9
   </td>
   <td>Are you worried about losing your housing
   </td>
   <td>YES
   </td>
  </tr>
  <tr>
   <td>In the last 12 months, was there a time when you did not have a steady place to sleep or slept in a shelter (including now)
   </td>
   <td>93669-0
   </td>
   <td>Are you homeless or worried that you might be in the future
   </td>
   <td>NO
   </td>
  </tr>
</table>


In the last example, both texts focus on housing, but each asks the question in a different way. Therefore, they cannot be mapped to one another. 

Now, let’s look at how you might map possible answers for “How hard is it for you to pay for the very basics like food, housing, medical care, and heating?”, which has a LOINC code of 76513-1.


<table>
  <tr>
   <td><strong>LOINC Code</strong>
   </td>
   <td><strong>Source Value</strong>
   </td>
   <td><strong>Mapped Value </strong>
   </td>
   <td><strong>Acceptable Mapping?</strong>
   </td>
  </tr>
  <tr>
   <td>76513-1
   </td>
   <td>Hard
   </td>
   <td>LA14745-6
   </td>
   <td>YES
   </td>
  </tr>
  <tr>
   <td>76513-1
   </td>
   <td>Not Hard at All
   </td>
   <td>LA31980-8
   </td>
   <td>YES
   </td>
  </tr>
  <tr>
   <td>76513-1
   </td>
   <td>Patient Refused
   </td>
   <td>OT
   </td>
   <td>YES
   </td>
  </tr>
  <tr>
   <td>76513-1
   </td>
   <td>Moderate
   </td>
   <td>LA6751-7
   </td>
   <td>NO
   </td>
  </tr>
</table>


The fourth example is not an acceptable mapping, because LA6751-7 is not a valid LOINC answer for LOINC Code 73513-1.


## Difficulty Finding Mappings? <a name="difficulty"></a>

It’s unlikely you will find appropriate LOINC codes for all of your SDOH data, that is okay and expected. Please add these unmappable SDOH you wish to include to the [shared mappings spreadsheet](https://docs.google.com/spreadsheets/d/1hvBT-Kd2PqmyFcldlnBmJvQw8YMXsNdoLDNIuzGxJDM/edit?usp=sharing) in the Unmappable tab. 

If you the lack of an appropriate LOINC mapping prevents you from providing SDOH data in one of the six focus areas (financial resource strain, food insecurity, social connectedness, stress, transportation, and housing), please let us know via Slack and we will work with you to try to find a solution. 


# How should we structure the data? <a name="how"></a>

We have separate instructions for each data model below to describe how to structure these data. 


## OMOP <a name="omop"></a>

OMOP sites will map records to LOINC and utilize the CONCEPT table to dictate the DOMAIN_ID for where to store this information. To provide this data element, adjust your ETL to include SDOH data as described above, and use those data to fill in an OBSERVATION or MEASUREMENT row. You can consult the OMOP CDM Wiki for specifications for each domain ([https://ohdsi.github.io/CommonDataModel/cdm53.html#OBSERVATION](https://ohdsi.github.io/CommonDataModel/cdm53.html#OBSERVATION) and [https://ohdsi.github.io/CommonDataModel/cdm53.html#MEASUREMENT](https://ohdsi.github.io/CommonDataModel/cdm53.html#MEASUREMENT)). In the wiki, you will find information on conventions and requirements for each field.


## PCORnet <a name="pcornet"></a>

PCORnet sites will use the OBS_GEN table to store this information. To provide this data element, adjust your ETL to include SDOH data as described above, and use that data to fill in an OBS_GEN row as shown below. (Fields not shown in the example are not required for N3C and may be _null_.) Note that these visits should also appear in your ENCOUNTER table.

Obsgen_result_text is used instead of obsgen_result_qual so as to not interfere with PCORnet’s established value set for _qual fields. If using obsgen_result_text presents a problem for your site, please let us know. 

_OBS_GEN Template for SDOH_


<table>
  <tr>
   <td>obsgenid
   </td>
   <td>patid
   </td>
   <td>encounterid
   </td>
   <td>obsgen_start_date
   </td>
   <td>obsgen_type
   </td>
   <td>obsggen_code
   </td>
   <td>obsgen_result_text
   </td>
   <td>obsgen_result_modifier
   </td>
   <td>obsgen_source
   </td>
  </tr>
  <tr>
   <td>{generated by your ETL}
   </td>
   <td>{patient attached to the visit}
   </td>
   <td>{visit id of the clinic visit}
   </td>
   <td>{date of entry}
   </td>
   <td>{vocabulary used, most often will be LOINC}
   </td>
   <td>{standardized code for SDOH question, usually will be LOINC code}
   </td>
   <td>{standardized answer, usually will be Loinc answer ID}
   </td>
   <td>TX
   </td>
   <td>{whichever option is appropriate for your site} 
   </td>
  </tr>
</table>


_OBS_GEN Example for SDOH_


<table>
  <tr>
   <td>obsgenid
   </td>
   <td>patid
   </td>
   <td>encounterid
   </td>
   <td>obsgen_start_date
   </td>
   <td>obsgen_type
   </td>
   <td>obsggen_code
   </td>
   <td>obsgen_result_text
   </td>
   <td>obsgen_result_modifier
   </td>
   <td>obsgen_source
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>P333
   </td>
   <td>E99
   </td>
   <td>2020-06-03
   </td>
   <td>LC
   </td>
   <td>93033-9
   </td>
   <td>LA32-8
   </td>
   <td>TX
   </td>
   <td>HC
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>P333
   </td>
   <td>E99
   </td>
   <td>2020-06-03
   </td>
   <td>LC
   </td>
   <td>93030-5
   </td>
   <td>LA30133-5
   </td>
   <td>TX
   </td>
   <td>HC
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>P333
   </td>
   <td>E99
   </td>
   <td>2020-06-03
   </td>
   <td>LC
   </td>
   <td>88122-7
   </td>
   <td>OT
   </td>
   <td>TX
   </td>
   <td>HC
   </td>
  </tr>
</table>



## i2b2/ACT <a name="act"></a>

 

ACT sites will use the OBSERVATION_FACT table to record SDOH facts. The N3C SDOH facts will use  standardized coding for both the question and answers (typically LOINC as described above). The code representing the question will be stored in the concept_cd column and the answer will be stored as a standardized code, usually representing an enumerated type, in the valueflag_cd column. The valtype_cd will be ‘T’ indicating that the fact will be an enumerated type or text. Remember that the modifier_cd must be set to '@' to enable query by value in i2b2. All other i2b2 ETL fact rules apply including corresponding visit_dimension and patient_dimension row entries.  (Fields not shown in the example are not required for N3C and may be _null_.) 

_OBSERVATION_FACT Template for SDOH Facts_


<table>
  <tr>
   <td>encounter_num
   </td>
   <td>start_date
   </td>
   <td>end_date
   </td>
   <td>patient_num
   </td>
   <td>concept_cd
   </td>
   <td>modifier_cd
   </td>
   <td>valtype_cd
   </td>
   <td>valueflag_cd
   </td>
  </tr>
  <tr>
   <td>{visit num}
   </td>
   <td>{date of survey
   </td>
   <td>
   </td>
   <td>{patient attached to the visit}
   </td>
   <td>{question LOINC code}
   </td>
   <td>@
   </td>
   <td>T
   </td>
   <td>{answer LOINC code}
   </td>
  </tr>
</table>


_OBSERVATION_FACT Example for SDOH Facts_


<table>
  <tr>
   <td>encounter_num
   </td>
   <td>start_date
   </td>
   <td>end_date
   </td>
   <td>patient_num
   </td>
   <td>concept_cd
   </td>
   <td>modifier_cd
   </td>
   <td>valtype_cd
   </td>
   <td>valueflag_cd
   </td>
  </tr>
  <tr>
   <td>12345678
   </td>
   <td>12-NOV-21
   </td>
   <td>
   </td>
   <td>3456789
   </td>
   <td>LOINC:93033-9
   </td>
   <td>@
   </td>
   <td>T
   </td>
   <td>LOINC:LA32-8
   </td>
  </tr>
</table>



## TriNetX <a name="tri"></a>

If you are populating your TriNetX data from one of the data models above, the best approach would be to use one of the above approaches in your upstream data, and then allow those data to flow through to TriNetX. 

If you are populating TriNetX directly from your EHR or a custom data warehouse, please load SDoH data into the Lab Results table. The code representing the question should be stored in Lab Observation Code field. The Result Type field should be set to “T” (which stands for “text”), and the answer code should be stored in Lab Results Text Value field. 

If you have any questions, please reach out to {n3c at trinetx dot com}. It is also helpful if you let the N3C team know via Slack if and when you plan to add this enriched data, so that we know to look out for it.
