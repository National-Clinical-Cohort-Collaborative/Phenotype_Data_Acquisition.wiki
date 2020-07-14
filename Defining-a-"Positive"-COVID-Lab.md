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

[Details coming soon]

**_ACT Sites:_**

[Details coming soon]
