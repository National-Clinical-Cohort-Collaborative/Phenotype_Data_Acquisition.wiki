In service of our goal to provide the richest possible dataset to support COVID-19 and long-COVID research, we are seeking sites willing to add new data elements to their common data models (and therefore N3C payloads). It is unlikely that you are supporting any of the below data elements already (though let us know if you are!); for this reason, we are providing guidance for extracting and mapping data elements and templates that you can use to store these data in your local CDMs, which will then flow through to your N3C payloads.

**So that we can process everyone’s payloads consistently, we ask that you use these design templates if you are going to provide these data elements.**

Have questions? Need to discuss how to apply this guidance at your site? Please reach out via the PASC Slack in the #data-enhancements channel.

Important Note on Privacy & Source/Raw Fields: These specifications require the inclusion of source/raw fields in some instances. Sites should verify these data fields do not include personally identifiable information before submitting data to N3C.

## Contents
* [Overview](#overview)
* [Mapping O<sub>2</sub> Devices](#mapping)
* [How should we structure the data?](#how)
	* [OMOP](#omop)
	* [PCORnet](#pcornet)
	* [i2b2/ACT](#act)
	* [TriNetX](#tri)

# Overview <a name="overview"></a>

**Why is this important?**

This is an important element for N3C research as a significant number of hospitalized COVID patients required oxygen supplementation and/or ventilation support from an oxygen device and/or a ventilator. Current CDM data do not capture oxygen supplementation with the necessary granularity. 

**What sites should implement this?**

Sites that have inpatient units with non-invasive and invasive O<sub>2</sub> supplementation/ventilator capacity. 

**Scope and Description**



* N3C will add oxygen supplementation and ventilator in a phased approach. This guidance describes the first phase, referred to here as “Tier 1”. 
* The Tier 1 Variable of O<sub>2</sub> device will answer the question  “At a given time during an inpatient stay, which O<sub>2</sub> device was the patient placed on to receive oxygen support?”. This encompasses any kind of O<sub>2</sub> device used for oxygen supplementation and/or respiratory support from oxygen cannulas to invasive ventilators. 
* When a patient is on an O<sub>2</sub> device, it is recorded at regular intervals. Please capture all of the date and time stamped values where appropriate. If the size of the resulting dataset at your site becomes a concern, please contact us for help.Sites will map O<sub>2 </sub>devices to a corresponding code in the SNOMED vocabulary or one of two custom codes. Details on the mapping process can be found below. 
* For one of the custom codes (“other oxygen device”), sites will need to bring in the raw/source value so that the N3C team can evaluate and review the mappings and to provide further guidance to sites (if need be). 

**Sourcing and defining O2 Device data for N3C**

For sites that have Epic as their source system, much of the O<sub>2</sub> device data will be found within flowsheets. We recommend searching for flowsheets named in the following list: '%vent %', '%O2%', '%oxy%' (or synonyms for this). Then, restrict to a flowsheet measure name of “O2 Device” (or synonyms for this at your site). However, you are not limited to this list and should investigate to make sure you are capturing most if not all of the O<sub>2</sub> devices of interest from the table below. 


# Mapping O<sub>2</sub> Devices <a name="mapping"></a>

In order to ensure usability in the N3C Enclave, O<sub>2</sub> devices must be mapped to standardized codes. The SNOMED class type “Physical Object” works well to describe O<sub>2</sub> devices, and therefore SNOMED will be used as the standardized codeset for O<sub>2</sub> devices. Two exceptions to this will require custom codes outside of SNOMED. **If you have any questions along the way or are unsure about a mapping, please reach out via the PASC Slack in the #data-enhancements channel.**

Each site must try to map to the most granular code possible, and we recommend the following multi-step approach to mapping:  



1. Start with the list of suggested mappings shown below and available in this [spreadsheet](https://docs.google.com/spreadsheets/d/1_Jhz-Diw-ValgJANwElAMkCoysArUgA3F3aab0vwq-o/edit?usp=sharing). This list is not exhaustive, rather it is  meant to be a starting place. 
2. If the source data contains values not captured in the list, sites should (a) look for alternative, valid SNOMED codes and (b) add the selected code to the [spreadsheet](https://docs.google.com/spreadsheets/d/1_Jhz-Diw-ValgJANwElAMkCoysArUgA3F3aab0vwq-o/edit?usp=sharing).  
    * We recommend using the [Athena tool](https://athena.ohdsi.org/search-terms/terms?domain=Device&conceptClass=Physical+Object&vocabulary=SNOMED&invalidReason=Valid&standardConcept=Standard&page=1&pageSize=15&query=) to find additional SNOMED codes. If using Athena, your search should include the following criteria in order to ensure the code is valid:  Domain ID = Device, Concept = Standard, Class ID = Physical Object, Vocabulary ID = SNOMED, Validity = Valid. 
3. If, after reviewing the suggested mappings and looking for alternative SNOMED mappings, you cannot find a valid mapping, you may use the custom code for “other oxygen devices”. Sites should only resort to the “other oxygen device” code if nothing else matches. The N3C Data Harmonization team will evaluate the source/raw values mapped to this code to determine if they can be harmonized. See data model specific instructions below. 
4. Finally, “room air”, which is often captured in the context of O<sub>2</sub> device data, particularly when a patient may be transitioning off of O<sub>2</sub> supplementation, requires a custom code. See data model specific instructions below. 

**Suggested O<sub>2</sub> SNOMED Mappings for N3C (Source: [N3C Tier 1 Oxygen SNOMED Codes Spreadsheet](https://docs.google.com/spreadsheets/d/1_Jhz-Diw-ValgJANwElAMkCoysArUgA3F3aab0vwq-o/edit?usp=sharing))**


<table>
  <tr>
   <td><strong>O<sub>2</sub> Device</strong>
   </td>
   <td><strong>VOCAB</strong>
   </td>
   <td><strong>CODE</strong>
   </td>
  </tr>
  <tr>
   <td>Aerosol oxygen mask
   </td>
   <td>SNOMED
   </td>
   <td>426851007
   </td>
  </tr>
  <tr>
   <td>Aerosol Tent, adult
   </td>
   <td>SNOMED
   </td>
   <td>468450007
   </td>
  </tr>
  <tr>
   <td>Aerosol Tent, pediatric
   </td>
   <td>SNOMED
   </td>
   <td>701256005
   </td>
  </tr>
  <tr>
   <td>Air-entrainment mask
   </td>
   <td>SNOMED
   </td>
   <td>428285009
   </td>
  </tr>
  <tr>
   <td>AMBU mask
   </td>
   <td>SNOMED
   </td>
   <td>371785003
   </td>
  </tr>
  <tr>
   <td>Basic nasal oxygen cannula
   </td>
   <td>SNOMED
   </td>
   <td>466713001
   </td>
  </tr>
  <tr>
   <td>BiPAP oxygen nasal cannula
   </td>
   <td>SNOMED
   </td>
   <td>425826004
   </td>
  </tr>
  <tr>
   <td>Blow by oxygen mask
   </td>
   <td>SNOMED
   </td>
   <td>425478008
   </td>
  </tr>
  <tr>
   <td>Continuing positive airway pressure unit
   </td>
   <td>SNOMED
   </td>
   <td>37874008
   </td>
  </tr>
  <tr>
   <td>Continuous positive airway pressure/Bilevel positive airway pressure mask
   </td>
   <td>SNOMED
   </td>
   <td>706226000
   </td>
  </tr>
  <tr>
   <td>CPAP nasal oxygen cannula
   </td>
   <td>SNOMED
   </td>
   <td>467645007
   </td>
  </tr>
  <tr>
   <td>Face tent oxygen delivery device
   </td>
   <td>SNOMED
   </td>
   <td>426294006
   </td>
  </tr>
  <tr>
   <td>High Flow Nasal Cannula, HFNC
   </td>
   <td>SNOMED
   </td>
   <td>426854004
   </td>
  </tr>
  <tr>
   <td>Low Flow Nasal Cannula
   </td>
   <td>SNOMED
   </td>
   <td>466713001
   </td>
  </tr>
  <tr>
   <td>Nasal Cannula (L)
   </td>
   <td>SNOMED
   </td>
   <td>466713001
   </td>
  </tr>
  <tr>
   <td>standard nasal cannula
   </td>
   <td>SNOMED
   </td>
   <td>466713001
   </td>
  </tr>
  <tr>
   <td>Non-rebreather oxygen mask
   </td>
   <td>SNOMED
   </td>
   <td>427591007
   </td>
  </tr>
  <tr>
   <td>Non-rebreathing oxygen face mask
   </td>
   <td>SNOMED
   </td>
   <td>463225005
   </td>
  </tr>
  <tr>
   <td>Oxygen administration face tent
   </td>
   <td>SNOMED
   </td>
   <td>464578003
   </td>
  </tr>
  <tr>
   <td>Oxygen mustache cannula
   </td>
   <td>SNOMED
   </td>
   <td>720744009
   </td>
  </tr>
  <tr>
   <td>Oxygen pendant cannula
   </td>
   <td>SNOMED
   </td>
   <td>720743003
   </td>
  </tr>
  <tr>
   <td>oxygen reservoir cannula
   </td>
   <td>SNOMED
   </td>
   <td>720742008
   </td>
  </tr>
  <tr>
   <td>Oxygen Ventilator
   </td>
   <td>SNOMED
   </td>
   <td>426160001
   </td>
  </tr>
  <tr>
   <td>Oxyhood
   </td>
   <td>SNOMED
   </td>
   <td>427594004
   </td>
  </tr>
  <tr>
   <td>Oxymask
   </td>
   <td>SNOMED
   </td>
   <td>336602003
   </td>
  </tr>
  <tr>
   <td>Oxymizer
   </td>
   <td>SNOMED
   </td>
   <td>720742008
   </td>
  </tr>
  <tr>
   <td>Partial rebreather oxygen mask
   </td>
   <td>SNOMED
   </td>
   <td>425926003
   </td>
  </tr>
  <tr>
   <td>Partial-rebreathing oxygen face mask
   </td>
   <td>SNOMED
   </td>
   <td>464233000
   </td>
  </tr>
  <tr>
   <td>Oxygen mask
   </td>
   <td>SNOMED
   </td>
   <td>336602003
   </td>
  </tr>
  <tr>
   <td>T-Piece with bag
   </td>
   <td>SNOMED
   </td>
   <td>415698007
   </td>
  </tr>
  <tr>
   <td>T-Piece without bag
   </td>
   <td>SNOMED
   </td>
   <td>415700003
   </td>
  </tr>
  <tr>
   <td>Trach Collar, Tracheostomy Collar
   </td>
   <td>SNOMED
   </td>
   <td>465839001
   </td>
  </tr>
  <tr>
   <td>Tracheostomy mask, aerosol
   </td>
   <td>SNOMED
   </td>
   <td>465256000
   </td>
  </tr>
  <tr>
   <td>Tracheostomy mask, oxygen
   </td>
   <td>SNOMED
   </td>
   <td>465839001
   </td>
  </tr>
  <tr>
   <td>Transtracheal oxygen catheter
   </td>
   <td>SNOMED
   </td>
   <td>426129001
   </td>
  </tr>
  <tr>
   <td>Ventilator
   </td>
   <td>SNOMED
   </td>
   <td>706172005
   </td>
  </tr>
  <tr>
   <td>Venturi Mask
   </td>
   <td>SNOMED
   </td>
   <td>428285009
   </td>
  </tr>
  <tr>
   <td>Venturi oxygen face mask
   </td>
   <td>SNOMED
   </td>
   <td>465433006
   </td>
  </tr>
</table>


**Example: Using the Custom Codes**

The items in the table below do not have a valid matching SNOMED code. It is possible that a clinician may recognize one of these times as being substantially similar to an existing, valid SNOMED code. However, we know that not all sites will have the ability to consult with a subject matter expert, so the custom Other O2 Device code may be used. 


<table>
  <tr>
   <td><strong>O<sub>2</sub> Device</strong>
   </td>
   <td><strong>Code (See data model for specific instructions below )</strong>
   </td>
  </tr>
  <tr>
   <td>Bag Mask
   </td>
   <td>Custom Other O2 Device Code 
   </td>
  </tr>
  <tr>
   <td>Bubble CPAP
   </td>
   <td>Custom Other O2 Device Code
   </td>
  </tr>
  <tr>
   <td>Face Bucket
   </td>
   <td>Custom Other O2 Device Code
   </td>
  </tr>
  <tr>
   <td>Manual Ventilation Bag
   </td>
   <td>Custom Other O2 Device Code
   </td>
  </tr>
  <tr>
   <td>NIV (non-invasive ventilator), Non-Invasive Positive Pressure
   </td>
   <td>Custom Other O2 Device Code
   </td>
  </tr>
  <tr>
   <td>optiflow
   </td>
   <td>Custom Other O2 Device Code
   </td>
  </tr>
  <tr>
   <td>Vapotherm
   </td>
   <td>Custom Other O2 Device Code
   </td>
  </tr>
  <tr>
   <td>Room Air
   </td>
   <td>Custom Room Air Code
   </td>
  </tr>
</table>



# How should we structure the data? <a name="how"></a>

We have separate instructions for each data model below. 


## OMOP <a name="omop"></a>

OMOP sites will follow the standard ETL process of mapping source codes extracted from the Flow Sheets to a standard vocabulary. It is the preference of the initial data enhancements for ventilation data to use terms with a Concept Class ID = Physical Object and Domain ID = Device. The table above provides guidance on the way to map Flow Sheet terms that do not map to a standard OMOP concept. In addition to the suggested mappings above, there may be additional values observed in your data that you wish to map. We suggest using the “Other oxygen device” code to start and report these values to the N3C DI&H team for consideration in this documentation. Values you map will correspond to a record in the CONCEPT table, which dictates a DOMAIN_ID. The DOMAIN_ID will tell you which domain to place the content into. Specifications for domains can be found in the OMOP CDM Wiki ([https://ohdsi.github.io/CommonDataModel/cdm53.html](https://ohdsi.github.io/CommonDataModel/cdm53.html)). \
 \
We have created a custom N3C concept_id to reflect custom concepts requested by clinicians. Below is an example of the CONCEPT records for representing these codes. At a minimum, use the concept_id specified in the first column to custom map your values into your OMOP CDM. The table below can be used to amend insert into your local CONCEPT table to include these custom mappings.


<table>
  <tr>
   <td><strong>concept_id</strong>
   </td>
   <td><strong>concept_name</strong>
   </td>
   <td><strong>domain_id</strong>
   </td>
   <td><strong>vocabulary_id</strong>
   </td>
   <td><strong>concept_class_id</strong>
   </td>
   <td><strong>standard_concept</strong>
   </td>
   <td><strong>concept_code</strong>
   </td>
   <td><strong>valid_start_date</strong>
   </td>
   <td><strong>valid_end_date</strong>
   </td>
   <td><strong>invalid_reason</strong>
   </td>
  </tr>
  <tr>
   <td>2004208004
   </td>
   <td>Other oxygen device
   </td>
   <td>Device
   </td>
   <td>N3C
   </td>
   <td>Physical Object
   </td>
   <td>NULL
   </td>
   <td>OT_O2_DEVICE
   </td>
   <td>1/1/1970
   </td>
   <td>12/31/2099
   </td>
   <td>NULL
   </td>
  </tr>
  <tr>
   <td>2004208005
   </td>
   <td>Room air (in the context of a device)
   </td>
   <td>Device
   </td>
   <td>N3C
   </td>
   <td>Physical Object
   </td>
   <td>NULL
   </td>
   <td>ROOM_AIR
   </td>
   <td>1/1/1970
   </td>
   <td>12/31/2099
   </td>
   <td>NULL
   </td>
  </tr>
</table>


This concept_id will be added to the N3C OMOP vocabulary tables inside the enclave. The ID number chosen was arbitrary. If it collides with a custom concept_id that you use locally, please let us know. Questions? Strike up a thread on the OHDSI Forum ([https://forums.ohdsi.org/](https://forums.ohdsi.org/)) and tag in the OMOP Vocabulary Team (**[@Dymshyts](https://forums.ohdsi.org/u/dymshyts)** **[@Christian_Reich](https://forums.ohdsi.org/u/christian_reich)** **[@Alexdavv](https://forums.ohdsi.org/u/alexdavv)** **[@krfeeney](https://forums.ohdsi.org/u/krfeeney)**).

A DEVICE_EXPOSURE record with a custom ROOM_AIR record would look like this:


<table>
  <tr>
   <td><strong>device_exposure_id</strong>
   </td>
   <td><strong>person_id</strong>
   </td>
   <td><strong>device_concept_id</strong>
   </td>
   <td><strong>device_exposure_start_date</strong>
   </td>
   <td><strong>device_exposure_start_datetime</strong>
   </td>
   <td><strong>device_exposure_end_date</strong>
   </td>
   <td><strong>device_exposure_end_datetime</strong>
   </td>
   <td><strong>device_type_concept_id</strong>
   </td>
   <td><strong>unique_device_id</strong>
   </td>
   <td><strong>quantity</strong>
   </td>
   <td><strong>provider_id</strong>
   </td>
   <td><strong>visit_occurence_id </strong>
   </td>
   <td><strong>visit_detail_id</strong>
   </td>
   <td><strong>device_source_value</strong>
   </td>
   <td><strong>device_source_concept_id</strong>
   </td>
  </tr>
  <tr>
   <td>123456
   </td>
   <td>007007007
   </td>
   <td>2004208005
   </td>
   <td>01-01-2022
   </td>
   <td>NULL
   </td>
   <td>NULL
   </td>
   <td>NULL
   </td>
   <td>32817
   </td>
   <td>NULL
   </td>
   <td>NULL
   </td>
   <td>008008008
   </td>
   <td>1234777
   </td>
   <td>1234678
   </td>
   <td>ROOM_AIR
   </td>
   <td>2004208005
   </td>
  </tr>
</table>


Assumption is that if populated, values in PROVIDER_ID would be information from the PROVIDER domain, VISIT_OCCURRENCE_ID would link to a record in the VISIT_OCCURRENCE domain, VISIT_DETAIL_ID would link to a record in the VISIT_DETAIL domain.


## PCORnet <a name="pcornet"></a>

PCORnet sites will use the OBS_GEN table to store Tier 1- O<sub>2</sub> device related flowsheet_ _information. To provide this data element, adjust your ETL to include the O<sub>2</sub> device variables as described above, and use those data to fill in an OBS_GEN row as shown below. (Fields not shown in the example are not required for N3C and may be null.) Note that these visits should also appear in your ENCOUNTER table



* If the O<sub>2</sub> device maps to a SNOMED code, OBSGEN_TYPE should equal ‘SM’ and OBGEN_CODE should include the SNOMED code. 
* If using either of the custom codes, OBSGEN_TYPE should equal ‘UD_N3C_O2_DEVICE’ and OBSGEN_CODE should include either ‘OT_O2_DEVICE’, or ‘ROOM_AIR’. 
* Please include the source O<sub>2</sub> device name in the RAW_OBSGEN_NAME field. We will be reviewing the source names for any O<sub>2</sub> device that has been mapped to the Custom code for OT_O2_DEVICE and then will help sites map to a more granular SNOMED code if one is available. 

_OBS_GEN Template for Tier 1: O<sub>2</sub> Devices_


<table>
  <tr>
   <td>OBSGENID
   </td>
   <td>PATID
   </td>
   <td>ENCOUNTERID
   </td>
   <td>OBSGEN_START_DATE
   </td>
   <td>OBSGEN_START_TIME
   </td>
   <td>OBSGEN_STOP_DATE
   </td>
   <td>OBSGEN_STOP_TIME
   </td>
   <td>OBSGEN_TYPE
   </td>
   <td>OBSGEN_CODE
   </td>
   <td>OBSGEN_TABLE_MODIFIED
   </td>
   <td>OBSGEN_ID_MODIFIED
   </td>
   <td>OBSGEN_SOURCE
   </td>
   <td>RAW_OBSGEN_NAME
   </td>
  </tr>
  <tr>
   <td>{generated by your ETL}
   </td>
   <td>{patient attached to the visit}
   </td>
   <td>{visit id of the clinic visit}
   </td>
   <td>{start date}
   </td>
   <td>{start time}
   </td>
   <td>{stop date, if available}
   </td>
   <td>{stop time, if available}
   </td>
   <td>UD_N3C_O2_DEVICE {custom type}
   </td>
   <td>{Custom code}
   </td>
   <td>ENC
   </td>
   <td> 
   </td>
   <td>{whichever option is appropriate for your site}
   </td>
   <td>{souce value}
   </td>
  </tr>
  <tr>
   <td>{generated by your ETL}
   </td>
   <td>{patient attached to the visit}
   </td>
   <td>{visit id of the clinic visit}
   </td>
   <td>{start date}
   </td>
   <td>{start time}
   </td>
   <td>{stop date, if available}
   </td>
   <td>{stop time, if available}
   </td>
   <td>{vocabulary used, most often will be SNOMED}
   </td>
   <td>{SNOMED code for O2 Device}
   </td>
   <td>ENC
   </td>
   <td> 
   </td>
   <td>{whichever option is appropriate for your site}
   </td>
   <td>{souce value} 
   </td>
  </tr>
</table>


_OBS_GEN Example for Tier 1: O<sub>2</sub> Devices_


<table>
  <tr>
   <td>OBSGENID
   </td>
   <td>PATID
   </td>
   <td>ENCOUNTERID
   </td>
   <td>OBSGEN_START_DATE
   </td>
   <td>OBSGEN_START_TIME
   </td>
   <td>OBSGEN_STOP_DATE
   </td>
   <td>OBSGEN_STOP_TIME
   </td>
   <td>OBSGEN_TYPE
   </td>
   <td>OBSGEN_CODE
   </td>
   <td>OBSGEN_TABLE_MODIFIED
   </td>
   <td>OBSGEN_ID_MODIFIED
   </td>
   <td>OBSGEN_SOURCE
   </td>
   <td>RAW_OBSGEN_NAME
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>P11
   </td>
   <td>E1
   </td>
   <td>5/11/2021
   </td>
   <td>00:00
   </td>
   <td> NULL
   </td>
   <td> NULL
   </td>
   <td>UD_N3C_O2_DEVICE
   </td>
   <td>ROOM_AIR
   </td>
   <td>ENC
   </td>
   <td>E1
   </td>
   <td>DR
   </td>
   <td>None (Room air)
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>P12
   </td>
   <td>E12
   </td>
   <td>5/11/2021
   </td>
   <td>00:00
   </td>
   <td> NULL
   </td>
   <td> NULL
   </td>
   <td>UD_N3C_O2_DEVICE
   </td>
   <td>OT_O2_DEVICE
   </td>
   <td>ENC
   </td>
   <td>E12
   </td>
   <td>DR
   </td>
   <td>Face Bucket
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>P25
   </td>
   <td>E3
   </td>
   <td>5/11/2021
   </td>
   <td>06:05
   </td>
   <td> NULL
   </td>
   <td> NULL
   </td>
   <td>SM
   </td>
   <td>428285009
   </td>
   <td>ENC
   </td>
   <td>E3
   </td>
   <td>DR
   </td>
   <td>Venturi mask;Other (Comment)
   </td>
  </tr>
</table>



## i2b2/ACT <a name="act"></a>

ACT sites will use the OBSERVATION_FACT table to record ventilator flowsheet facts. Follow the instructions above for mapping to SNOMED code (see Mapping O<sub>2</sub> Devices). When mapping please place the SNOMED CT code in the concept_cd field with the namespace/prefix ‘SNOMED:’. If you are unable to find an appropriate SNOMED code to match your source value, please map to N3C specific code ‘N3C:OT_O2_DEVICE’, set the modifer_cd to RAW and place the non-PHI source value in your observation_blob field. This will help the N3C DI&H team determine if further harmonization is possible. If the source value indicates ‘Room Air’ please map to N3C specific code ‘N3C:ROOM_AIR’. Again remember for any row where you supply raw source data in the observation blob field be sure to set the modifier_cd to ‘RAW’. 

 All other i2b2 ETL fact rules apply including corresponding visit_dimension and patient_dimension row entries. 

_[OBSERVATION_FACT]  Template for Oxygen Supplementation and Ventilator Facts_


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
   <td>valtype_cd
   </td>
   <td>valueflag_cd
   </td>
   <td>modifier_cd
   </td>
   <td>observation_blob
   </td>
  </tr>
  <tr>
   <td>{visit num}
   </td>
   <td>{date of event}
   </td>
   <td>
   </td>
   <td>{patient attached to the visit}
   </td>
   <td>{ventilator type SNOMED code}
   </td>
   <td>T
   </td>
   <td>{answer LOINC code}
   </td>
   <td>{‘RAW’ when data is placed in the observation_blob field, otherwise NULL}
   </td>
   <td>{raw source value for ventilator type OTHER only}
   </td>
  </tr>
</table>


_[OBSERVATION_FACT] Example for Oxygen Supplementation and Ventilator Facts_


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
   <td>valtype_cd
   </td>
   <td>valueflag_cd
   </td>
   <td>modifier_cd
   </td>
   <td>observation_blob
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
   <td>SNOMED:466713001
   </td>
   <td>T
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>NULL
   </td>
  </tr>
  <tr>
   <td>23456789
   </td>
   <td>12-NOV-21
   </td>
   <td>
   </td>
   <td>4567890
   </td>
   <td>N3C:OT_O2_DEVICE
   </td>
   <td>T
   </td>
   <td>
   </td>
   <td>RAW
   </td>
   <td>other O<sub>2</sub> Device name from source
   </td>
  </tr>
  <tr>
   <td>34567890
   </td>
   <td>12-NOV-21
   </td>
   <td>
   </td>
   <td>5678901
   </td>
   <td>N3C:ROOM_AIR
   </td>
   <td>T
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>NULL
   </td>
  </tr>
</table>



## TriNetX <a name="tri"></a>

If you are populating your TriNetX data from one of the data models above, the best approach would be to use one of the above approaches in your upstream data, and then allow those data to flow through to TriNetX. If you are populating TriNetX directly from your EHR or a custom data warehouse, please load Hospital Oxygen Supplementation and Ventilator Data into the **Procedure** table. The code representing the O<sub>2</sub> Device should be stored in the **Code** field.

If you have any questions, please reach out to {n3c at trinetx dot com}. It is also helpful if you let the N3C team know via Slack if and when you plan to add this enriched data, so that we know to look out for it.
