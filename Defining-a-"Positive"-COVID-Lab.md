<!-- Copy and paste the converted output. -->

<!-----
NEW: Check the "Suppress top comment" option to remove this info from the output.

Conversion time: 0.361 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β29
* Tue Jul 14 2020 06:43:38 GMT-0700 (PDT)
* Source doc: Untitled document
----->


**Defining Positive Labs**

As of phenotype 2.0, we are requiring sites to take one extra step before running the phenotype code: define the different ways that a “positive” COVID lab test appears in your site’s data. COVID lab results are generally string/qualitative results, like “Positive,” “Detected,” etc.--but this is not necessarily consistent across sites. For this reason, we need your help to make this part of the code work for your data specifically.

_This only applies to COVID labs;_ there is no requirement to map ALL of your string/qualitative labs in this way. 

Specific instructions on how to execute this step can be found below, broken out for each of the data models.

**_PCORnet Sites:_**

In the phenotype script, look for this code block; this happens to be the Oracle version:


```
--The ways that your site describes a positive COVID test
covid_pos_list as (SELECT 'POSITIVE' as word FROM DUAL UNION SELECT 'DETECTED' as word from DUAL)
```


The general idea is that you either need to keep, replace, or add to the list of terms in this code block to reflect the variations that your site uses for a positive test. Above, we are looking for either “POSITIVE” or “DETECTED.” 


If you are already mapping your COVID lab results to the controlled vocabulary in RESULT_QUAL, you will most likely be able to run this without changing it. (It is probably still worth making sure that you do not have other variations of "positive" in your COVID lab data, just to be safe.) If the only place that your qualitative lab results are stored is in the RAW_LAB_RESULT column, or if you’re not bringing in qualitative labs at all, please stop by [office hours](https://covid.cd2h.org/N3C_calendar).

**_OMOP Sites:_**

In the phenotype script,  look for this code block (lines 180-198 in Oracle, lines 148-168 in MS SQL Server, lines 141-156 in Postgres, lines 137-156 in Google BigQuery), this happens to be in the MS SQL version:

````
		AND measurement_date >= DATEFROMPARTS(2020, 01, 01)
		AND (
			-- The value_as_concept field is where we store standardized qualitative results
			-- The concept ids here represent LOINC or SNOMED codes for standard ways to code a lab that is positive
			value_as_concept_id IN (
				4126681 -- Detected
				,45877985 -- Detected
				,45884084 -- Positive
				,9191 --- Positive 
				,4181412 -- Present
				,45879438 -- Present
				,45881802 -- Reactive
				)
			-- To be exhaustive, we also look for Positive strings in the value_source_value field
			OR value_source_value IN (
				'Positive'
				,'Present'
				,'Detected'
				,'Reactive'
				)
````

Above, the query is first looking for these qualitative values in the [MEASUREMENT](https://ohdsi.github.io/CommonDataModel/cdm531.html#measurement) VALUE_AS_A_CONCEPT field (where you would normally store the standardized version of your qualitative results). Below are a list of categorical results that can be mapped to VALUE_AS_CONCEPT_IDs:
<table>
<tr>
<td><strong>VALUE_AS_CONCEPT_ID</strong>
</td>
<td><strong>Description</strong>
</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/4126681">4126681</a></td>
<td>Detected</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45877985">45877985</a></td>
<td>Detected</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45884084">45884084</a></td>
<td>Positive</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/9191">9191</a></td>
<td>Positive</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/4181412">4181412</a></td>
<td>Present</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45879438">45879438</a></td>
<td>Present</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45881802">45881802</a></td>
<td>Reactive</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45878583">45878583</a></td>
<td>Negative</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/9189">9189</a></td>
<td>Negative</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45876469">45876469</a></td>
<td>Confirm Negative</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45876469">45876469</a></td>
<td>Confirm Negative</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/45880296">45880296</a></td>
<td>Not detected</td>
</tr>
<tr>
<td><a href="https://athena.ohdsi.org/search-terms/terms/9190">9190</a></td>
<td>Not detected</td>
</tr>
</table>

If you have not mapped your VALUE_SOURCE_VALUE field (where you would normally store the source version of your qualitative results), we have included a query to looking for either “POSITIVE”, "PRESENT", “DETECTED", or "REACTIVE" strings in this field. The general idea is that you either need to keep, replace, or add to the list of terms in this code block to reflect the variations that your site uses for a positive test. 

If the only place that your qualitative lab results are stored is in the VALUE_SOURCE_VALUE column, or if you’re not bringing in qualitative labs at all, please stop by [office hours](https://covid.cd2h.org/N3C_calendar) to discuss ways to modify this query for your data.

If you need assistance mapping your local COVID tests into the LOINC vocabulary, we recommend reading the [COVID-19 TestNorm JAMIA Paper](https://academic.oup.com/jamia/article/doi/10.1093/jamia/ocaa145/5860833) and visit the [COVID-19 TestNorm Tool and GitHub Repo](https://github.com/OHDSI/NLPTools). This will at least get your local COVID test names to be mapped to a standard. During office hours, we can discuss the ways to utilize the VALUE_SOURCE_VALUE field to find strings related to lab-confirmed cases.

**_ACT Sites:_**

The ACT scripts assume that the ACT_COVID ontology (https://github.com/shyamvis/ACT-COVID-Ontology/tree/master/ontology) has been implemented and all qualitative values have been mapped per ACT guidelines. In the phenotype script, look for the code block following the comment --MAPPING POSITIVE LAB VALUES. Below is an example:

````
--MAPPING POSITIVE LAB VALUES
--patients with positive covid lab test
--Option #1
covid_lab_pos as
(SELECT 
    distinct OBSERVATION_FACT.PATIENT_NUM
    FROM @cdmDatabaseSchema.OBSERVATION_FACT 
    	WHERE OBSERVATION_FACT.START_DATE >= CAST('01-JAN-2020' as TIMESTAMP) AND  
	(OBSERVATION_FACT.CONCEPT_CD like 'LOINC:% POSITIVE'
		OR OBSERVATION_FACT.CONCEPT_CD = 'UMLS:C1335447' 
		OR OBSERVATION_FACT.CONCEPT_CD = 'ACT|LOCAL|LAB:ANY POSITIVE ANTIBODY TEST')
 ),
--Option #2 if you have not mapped to the ACT COVID Ontology
--Search TVAL_CHAR for your COVID labs for strings that mean Positive. YOu may need to increase the list in the 
--WHERE clause below
--covid_lab_pos as
--(SELECT 
--    DISTINCT OBSERVATION_FACT.PATIENT_NUM
--    FROM @cdmDatabaseSchema.OBSERVATION_FACT 
--	 JOIN COVID_LOINC ON LOINC = OBSERVATION_FACT.CONCEPT_CD
--       WHERE (UPPER(OBSERVATION_FACT.TVAL_CHAR) like 'POSITIVE' OR UPPER(OBSERVATION_FACT.TVAL_CHAR) LIKE 'DETECT%')
--        AND OBSERVATION_FACT.START_DATE >= CAST('01-JAN-2020' as TIMESTAMP) 
--),

````

Above, Option #1 the query is looking for any CONCEPT_CDs that match a LOINC positive value or a derived positive antigen test (UMLS:C1335447) or derived positive antibody test (ACT|LOCAL|LAB:ANY POSITIVE ANTIBODY TEST) for labs that your site do not yet have definitive LOINC coding. 

If you have not yet mapped to the ACT specification you can comment out option #1 and uncomment option #2. Option #2 will search concepts with LOINC values from the COVID_LOINC list (specified at the beginning of the script) AND TVAL_CHAR strings that match the list in the WHERE clause. In the default code it will look for the strings 'POSITIVE' and 'DETECT%'. If your site has other strings you will have to add to them to the where clause. 

For more information on how to map COVID labs to the ACT Ontology see https://github.com/shyamvis/ACT-COVID-Ontology/blob/master/ontology/ExampleStepsForMappingLabs.md

If you require assistance in determining the best way to map your qualitative lab results please stop by [office hours](https://covid.cd2h.org/N3C_calendar).