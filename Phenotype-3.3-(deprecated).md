<!-- Copy and paste the converted output. -->

<!-----
NEW: Check the "Suppress top comment" option to remove this info from the output.

Conversion time: 3.835 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β29
* Wed Nov 11 2020 12:54:41 GMT-0800 (PST)
* Source doc: CovidPhenotype_MarkdownVersion
* Tables are currently converted to HTML tables.
----->


**COVID-19 Phenotype Documentation, Version 3.3 (Last updated 6/4/2021)**

**Objective**: To identify lab-confirmed, suspected, and possible cases of COVID-19, and demographically match (on age group, sex, race, and ethnicity) those cases to controls who have tested negative/equivocal for COVID-19, at a ratio of 1:2 (cases:controls).

**Note**: The phenotype is specifically designed to include criteria that would be queryable in most clinical common data models (CDMs), including OMOP, PCORnet, ACT, and TriNetX. _This may not enable inclusion of certain criteria that would otherwise be available_ (e.g., in a local data warehouse), such as temperature, O2 sat measurements, isolation flags, and information gleaned from clinical notes.


**#########################################**

**Phenotype Inclusion Criteria:**

**Cases:**



*   No age or demographic restrictions.
*   Use 1/1/2020 as the start date.
*   Patient must have:
    *   **ONE** or more of the lab tests in the Labs table (below), with a _positive_ result. (Different institutions use different terms/values for “positive”; see [this article](https://github.com/National-COVID-Cohort-Collaborative/Phenotype_Data_Acquisition/wiki/Defining-a-%22Positive%22-COVID-Lab) for more details.

        **OR**

    *   **ONE** or more of the “Strong Positive” diagnosis codes from the ICD-10 or SNOMED tables (below)

        **OR**

    *   **TWO** or more of the “Weak Positive” diagnosis codes from the ICD-10 or SNOMED tables (below) _during the same encounter or on the same date_, on or prior to 5/1/2020

**Controls:**



*   No age or demographic restrictions.
*   Use 1/1/2020 as the start date.
*   Patient must have **ONE** or more of the lab tests in the Labs table (below), with a _non-positive _result. 
*   Patient must **NOT** have qualified as a case.
*   There must be at least 10 days between patient's minimum and maximum encounter date in the EHR. (Eliminates patients who have _only_ been seen for a COVID test.)

**#########################################**

**Labs**


<table>
  <tr>
   <td><strong>LOINC Code</strong>
   </td>
   <td><strong>Name</strong>
   </td>
   <td><strong>Provenance</strong>
   </td>
  </tr>
  <tr>
   <td>94306-8
   </td>
   <td>SARS coronavirus 2 RNA panel, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94307-6
   </td>
   <td>SARS-CoV-2 N gene, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94308-4
   </td>
   <td>SARS-CoV-2 N gene, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94309-2
   </td>
   <td>SARS-CoV-2 RNA, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94311-8
   </td>
   <td>SARS-CoV-2 N gene, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94312-6
   </td>
   <td>SARS-CoV-2 N gene, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94314-2
   </td>
   <td>SARS-CoV-2 RdRp gene, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94316-7
   </td>
   <td>SARS-CoV-2 N gene, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94500-6
   </td>
   <td>SARS-CoV-2 RNA, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94503-0
   </td>
   <td>SARS coronavirus 2 IgG and IgM panel, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94504-8
   </td>
   <td>SARS coronavirus 2 IgG and IgM panel, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94505-5
   </td>
   <td>SARS-CoV-2 IgG, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94506-3
   </td>
   <td>SARS-CoV-2 IgM, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94507-1
   </td>
   <td>SARS-CoV-2 IgG, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94508-9
   </td>
   <td>SARS-CoV-2 IgM, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94510-5
   </td>
   <td>SARS-CoV-2 N gene, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94511-3
   </td>
   <td>SARS-CoV-2 ORF1ab region, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94531-1
   </td>
   <td>SARS coronavirus 2 RNA panel, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94533-7
   </td>
   <td>SARS-CoV-2 N gene, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94534-5
   </td>
   <td>SARS-CoV-2 RdRp gene, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94547-7
   </td>
   <td>SARS-CoV-2 IgG + IgM, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94558-4
   </td>
   <td>SARS-CoV-2 Ag, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94559-2
   </td>
   <td>SARS-CoV-2 ORF1ab region, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94562-6
   </td>
   <td>SARS-CoV-2 IgA, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94563-4
   </td>
   <td>SARS-CoV-2 IgG, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94564-2
   </td>
   <td>SARS-CoV-2 IgM, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94565-9
   </td>
   <td>SARS-CoV-2 RNA, nasopharyngeal specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94639-2
   </td>
   <td>SARS-CoV-2 ORF1ab region, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94640-0
   </td>
   <td>SARS-CoV-2 S gene, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94641-8
   </td>
   <td>SARS-CoV-2 S gene, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94642-6
   </td>
   <td>SARS-CoV-2 S gene, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94643-4
   </td>
   <td>SARS-CoV-2 S gene, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94644-2
   </td>
   <td>SARS-CoV-2 ORF1ab region, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94645-9
   </td>
   <td>SARS-CoV-2 RdRp gene, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94646-7
   </td>
   <td>SARS-CoV-2 RdRp gene, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94660-8
   </td>
   <td>SARS-CoV-2 RNA, serum/plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94661-6
   </td>
   <td>SARS-CoV-2 antibody interpretation
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94720-0
   </td>
   <td>SARS-CoV-2 IgA, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94745-7
   </td>
   <td>SARS-CoV-2 RNA, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94746-5
   </td>
   <td>SARS-CoV-2 RNA, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94756-4
   </td>
   <td>SARS-CoV-2 N gene, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94757-2
   </td>
   <td>SARS-CoV-2 N gene, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94759-8
   </td>
   <td>SARS-CoV-2 N overall result, nasopharyngeal specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94760-6
   </td>
   <td>SARS-CoV-2 N gene result, nasopharyngeal specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94761-4
   </td>
   <td>SARS-CoV-2 IgG Ab, DBS
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94762-2
   </td>
   <td>SARS-CoV-2 Ab qualitative
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94763-0
   </td>
   <td>SARS-CoV-2, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94764-8
   </td>
   <td>SARS-CoV-2 whole genome
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94766-3
   </td>
   <td>SARS-CoV-2 N gene, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94767-1
   </td>
   <td>SARS-CoV-2 S gene, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94768-9
   </td>
   <td>SARS-CoV-2 IgA, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94769-7
   </td>
   <td>SARS-CoV-2 IgA, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94819-0
   </td>
   <td>SARS-CoV-2 N gene, unspecified specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94822-4
   </td>
   <td>SARS-CoV-2 RNA, saliva
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>94845-5
   </td>
   <td>SARS-CoV-2 RNA, saliva
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95125-1
   </td>
   <td>SARS-CoV-2 IgA+IgM, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95406-5
   </td>
   <td>SARS-CoV-2 RNA, nose
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95409-9
   </td>
   <td>SARS-CoV-2 N gene, nose
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95410-7
   </td>
   <td>SARS-CoV-2 neutralizing antibody, serum
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95411-5
   </td>
   <td>SARS-CoV-2 neutralizing antibody, serum
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95416-4
   </td>
   <td>SARS-CoV-2 IgM Ab, DBS
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95424-8
   </td>
   <td>SARS-CoV-2 RNA, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95425-5
   </td>
   <td>SARS-CoV-2 N gene, saliva
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95427-1
   </td>
   <td>SARS-CoV-2 IgA Ab, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95428-9
   </td>
   <td>SARS-CoV-2 IgM Ab, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95429-7
   </td>
   <td>SARS-CoV-2 IgG Ab, serum or plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95521-1
   </td>
   <td>SARS-CoV-2 N gene, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95522-9
   </td>
   <td>SARS-CoV-2 N gene, respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95209-3
   </td>
   <td>SARS-CoV+SARS-CoV-2 (COVID-19) Ag [Presence] in Respiratory specimen by Rapid immunoassay
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95542-7**
   </td>
   <td>SARS-CoV-2 (COVID-19) Ab [Presence] in Serum, Plasma or Blood 
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95608-6**
   </td>
   <td>SARS-CoV-2 (COVID-19) RNA [Presence] in Respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95609-4**
   </td>
   <td>SARS-CoV-2 (COVID-19) S gene [Presence] in Respiratory specimen 
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95824-9**
   </td>
   <td>SARS-CoV-2 (COVID-19) ORF1ab region [Presence] in Saliva (oral fluid)
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95825-6**
   </td>
   <td>SARS-CoV-2 (COVID-19) Ab [Presence] in DBS
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95826-4**
   </td>
   <td>SARS-CoV-2 (COVID-19) RNA panel - Saliva
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95970-0**
   </td>
   <td>SARS-CoV-2 (COVID-19) specific TCRB gene rearrangements [Presence] in Blood
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95971-8**
   </td>
   <td>SARS-CoV-2 stimulated gamma interferon [Presence] in Blood
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95972-6**
   </td>
   <td>SARS-CoV-2 stimulated gamma interferon release by T-cells [Units/volume]
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>95973-4**
   </td>
   <td>SARS-CoV-2 stimulated gamma interferon release by T-cells [Units/volume] in Blood
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>96091-4**
   </td>
   <td>SARS-CoV-2 (COVID-19) RdRp gene [Presence] in Saliva (oral fluid)
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>96119-3**
   </td>
   <td>SARS-CoV-2 (COVID-19) Ag [Presence] in Upper respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>96120-1**
   </td>
   <td>SARS-CoV-2 (COVID-19) RdRp gene [Presence] in Lower respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>96123-5**
   </td>
   <td>SARS-CoV-2 (COVID-19) RdRp gene [Presence] in Upper respiratory specimen
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>96448-6**
   </td>
   <td>SARS-CoV-2 (COVID-19) N gene [Presence] in Saliva (oral fluid) 
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>96603-6**
   </td>
   <td>SARS-CoV-2 (COVID-19) S protein RBD neutralizing antibody [Presence] in Serum or Plasma
   </td>
   <td><a href="https://loinc.org/sars-coronavirus-2/">https://loinc.org/sars-coronavirus-2/</a>
   </td>
  </tr>
  <tr>
   <td>NULL*
   </td>
   <td>Upper(Name) LIKE ‘%COVID-19%’
   </td>
   <td>
   </td>
  </tr>
</table>


*****For non-LOINC-coded covid lab tests at your institution, the string pattern to match in the name may be different then the one shown here. We encourage you to try different combinations per the naming practices at your site (“coronavirus,” “ncov,” “sars-cov,” etc.).

**New LOINCs added in this phenotype version

**Diagnosis Codes**


<table>
  <tr>
   <td><strong>ICD-10-CM Code</strong>
   </td>
   <td><strong>Diagnosis Name</strong>
   </td>
   <td><strong>Provenance (if known)</strong>
   </td>
   <td><strong>Confidence Level</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td>B97.21
   </td>
   <td>SARS-associated coronavirus as the cause of diseases classified elsewhere
   </td>
   <td>PCORnet 
   </td>
   <td>Strong positive prior to 4/1/2020; weak positive after 4/1/2020
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>B97.29
   </td>
   <td>Other coronavirus as the cause of diseases classified elsewhere
   </td>
   <td>PCORnet; CDC coding guidance 2/2/2020
   </td>
   <td>Strong positive prior to 4/1/2020; weak positive after 4/1/2020
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>U07.1
   </td>
   <td>2019-nCoV acute respiratory disease
   </td>
   <td>PCORnet slide deck; <a href="https://www.who.int/classifications/icd/covid19/en/">https://www.who.int/classifications/icd/covid19/en/</a>
   </td>
   <td>Strong positive
   </td>
   <td>Code effective as of 4/1/2020
   </td>
  </tr>
<tr>
   <td>J12.82
   </td>
   <td>Pneumonia due to coronavirus disease 2019
   </td>
   <td>
   </td>
   <td>Strong positive
   </td>
   <td>Code effective as of 1/1/2021
   </td>
  </tr>
<tr>
   <td>M35.81
   </td>
   <td>Multisystem inflammatory syndrome
   </td>
   <td>
   </td>
   <td>Strong positive
   </td>
   <td>Code effective as of 1/1/2021
   </td>
  </tr>
  <tr>
   <td>Z11.59
   </td>
   <td>Screening for viral diseases
   </td>
   <td>CDC coding guidance 4/1/2020
   </td>
   <td>Asymptomatic
   </td>
   <td>Code effective for this purpose as of 4/1/2020 (used to code screenings for other viruses as well, so not extremely specific.)
   </td>
  </tr>
  <tr>
   <td>Z20.828
   </td>
   <td>Contact with and (suspected) exposure to other viral communicable diseases
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
   <td>Exposure only
   </td>
  </tr>
  <tr>
   <td>B34.2
   </td>
   <td>Coronavirus infection, unspecified
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
   <td>CDC 2/2/2020 guidance specifically says NOT to use this code; however, likely appears in EHR code “pick lists” for covid
   </td>
  </tr>
  <tr>
   <td>R50.X
   </td>
   <td>Fever
   </td>
   <td>PCORnet
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>R05.X
   </td>
   <td>Cough
   </td>
   <td>PCORnet
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>R06.0X
   </td>
   <td>Dyspnea
   </td>
   <td>PCORnet
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>J12.X; J18.X
   </td>
   <td>Pneumonia
   </td>
   <td>PCORnet
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>J20.X; J40.X
   </td>
   <td>Bronchitis (acute or nonspecified)
   </td>
   <td>PCORnet
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>J21.X
   </td>
   <td>Acute bronchiolitis
   </td>
   <td>PCORnet
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>J96.X
   </td>
   <td>Respiratory failure
   </td>
   <td>PCORnet
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>J22.X
   </td>
   <td>Unspecified acute lower respiratory infection
   </td>
   <td>PCORnet
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>J06.9
   </td>
   <td>Acute upper respiratory infection, unspecified
   </td>
   <td>PCORnet
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>J98.8
   </td>
   <td>Other specified respiratory disorders
   </td>
   <td>PCORnet
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>J80.X
   </td>
   <td>Acute respiratory distress syndrome
   </td>
   <td>PCORnet
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>R43.0
   </td>
   <td>Anosmia
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>R43.2
   </td>
   <td>Parageusia
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>R07.1
   </td>
   <td>Chest pain on breathing
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>R68.83
   </td>
   <td>Chills (without fever)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
   <td>
   </td>
  </tr>
</table>


**SNOMED codes**


<table>
  <tr>
   <td><strong>SNOMED Code</strong>
   </td>
   <td><strong>Name</strong>
   </td>
   <td><strong>Provenance</strong>
   </td>
   <td><strong>Confidence Level</strong>
   </td>
  </tr>
  <tr>
   <td>840539006 
   </td>
   <td>Disease caused by 2019 novel coronavirus (disorder)
   </td>
   <td>OHDSI 
   </td>
   <td>Strong positive
   </td>
  </tr>
  <tr>
   <td>840544004 
   </td>
   <td>Suspected disease caused by 2019 novel coronavirus (situation)
   </td>
   <td>OHDSI 
   </td>
   <td>Strong positive
   </td>
  </tr>
  <tr>
   <td>840546002
   </td>
   <td>Exposure to severe acute respiratory syndrome coronavirus 2 (event)
   </td>
   <td>NIH VSAC
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>103001002
   </td>
   <td>Feeling feverish (finding)
   </td>
   <td>NIH VSAC
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>11833005
   </td>
   <td>Dry cough (finding)
   </td>
   <td>NIH VSAC
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>267036007
   </td>
   <td>Dyspnea (finding)
   </td>
   <td>NIH VSAC
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>28743005
   </td>
   <td>Productive cough (finding)
   </td>
   <td>NIH VSAC
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>36955009
   </td>
   <td>Loss of taste (finding)
   </td>
   <td>NIH VSAC
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>426000000
   </td>
   <td>Fever greater than 100.4 Fahrenheit
   </td>
   <td>NIH VSAC
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>44169009
   </td>
   <td>Loss of sense of smell (finding)
   </td>
   <td>NIH VSAC
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>49727002
   </td>
   <td>Cough (finding)
   </td>
   <td>NIH VSAC
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>135883003
   </td>
   <td>Cough with fever (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>161855003
   </td>
   <td>Complaining of shivering (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>161939006
   </td>
   <td>Breathless - moderate exertion (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>161940008
   </td>
   <td>Breathless - mild exertion (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>161941007
   </td>
   <td>Dyspnea at rest (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>2237002
   </td>
   <td>Pleuritic pain (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>23141003
   </td>
   <td>Gasping for breath (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>247410004
   </td>
   <td>Painful cough (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>274640006
   </td>
   <td>Fever with chills (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>274664007
   </td>
   <td>Chest pain on breathing (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>284523002
   </td>
   <td>Persistent cough (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>386661006
   </td>
   <td>Fever (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>409702008
   </td>
   <td>Hyperpyrexia (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>426976009
   </td>
   <td>Pain provoked by breathing (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>43724002
   </td>
   <td>Chill (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>60845006
   </td>
   <td>Dyspnea on exertion (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
  <tr>
   <td>75483001
   </td>
   <td>Breathing painful (finding)
   </td>
   <td>
   </td>
   <td>Weak positive
   </td>
  </tr>
</table>

**New ICD-10s added in this phenotype version

**OMOP-only codes (“emergency codes” used as placeholders; only applies to OMOP)**


<table>
  <tr>
   <td><strong>OMOP Concept Code</strong>
   </td>
   <td><strong>Name</strong>
   </td>
   <td><strong>Provenance/Comment</strong>
   </td>
   <td><strong>Confidence Level</strong>
   </td>
  </tr>
  <tr>
   <td>756029
   </td>
   <td>Measurement of Severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2) in Respiratory specimen
   </td>
   <td><em>Only count this if used in the measurement table.</em>
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>756065
   </td>
   <td>Measurement of Severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2) in Unspecified specimen
   </td>
   <td><em>Only count this if used in the measurement table.</em>
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>756084
   </td>
   <td>Measurement of Severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2) using Nucleic acid amplification technique in Unspecified specimen
   </td>
   <td><em>Only count this if used in the measurement table.</em>
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>756055
   </td>
   <td>Measurement of Severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2)
   </td>
   <td><em>Only count this if used in the measurement table.</em>
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>756085
   </td>
   <td>Measurement of Severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2) using Nucleic acid amplification technique in Respiratory specimen
   </td>
   <td><em>Only count this if used in the measurement table.</em>
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>756023
   </td>
   <td>Acute bronchitis caused by severe acute respiratory syndrome coronavirus 2
   </td>
   <td><a href="https://github.com/OHDSI/Covid-19/wiki/Release">https://github.com/OHDSI/Covid-19/wiki/Release</a> 
   </td>
   <td>Strong positive
   </td>
  </tr>
  <tr>
   <td>756031
   </td>
   <td>Bronchitis caused by severe acute respiratory syndrome coronavirus 2
   </td>
   <td><a href="https://github.com/OHDSI/Covid-19/wiki/Release">https://github.com/OHDSI/Covid-19/wiki/Release</a> 
   </td>
   <td>Strong positive
   </td>
  </tr>
  <tr>
   <td>756039
   </td>
   <td>Respiratory infection caused by severe acute respiratory syndrome coronavirus 2
   </td>
   <td><a href="https://github.com/OHDSI/Covid-19/wiki/Release">https://github.com/OHDSI/Covid-19/wiki/Release</a> 
   </td>
   <td>Strong positive
   </td>
  </tr>
  <tr>
   <td>756044
   </td>
   <td>Acute respiratory distress syndrome (ARDS) caused by severe acute respiratory syndrome coronavirus 2
   </td>
   <td><a href="https://github.com/OHDSI/Covid-19/wiki/Release">https://github.com/OHDSI/Covid-19/wiki/Release</a> 
   </td>
   <td>Strong positive
   </td>
  </tr>
  <tr>
   <td>756061
   </td>
   <td>Asymptomatic infection caused by severe acute respiratory syndrome coronavirus 2
   </td>
   <td><a href="https://github.com/OHDSI/Covid-19/wiki/Release">https://github.com/OHDSI/Covid-19/wiki/Release</a> 
   </td>
   <td>Strong positive
   </td>
  </tr>
  <tr>
   <td>756081
   </td>
   <td>Infection of lower respiratory tract caused by severe acute respiratory syndrome coronavirus 2
   </td>
   <td><a href="https://github.com/OHDSI/Covid-19/wiki/Release">https://github.com/OHDSI/Covid-19/wiki/Release</a> 
   </td>
   <td>Strong positive
   </td>
  </tr>
  <tr>
   <td>37310285
   </td>
   <td>Pneumonia caused by 2019 novel coronavirus
   </td>
   <td><a href="https://github.com/OHDSI/Covid-19/wiki/Release">https://github.com/OHDSI/Covid-19/wiki/Release</a> 
   </td>
   <td>Strong positive
   </td>
  </tr>
</table>
