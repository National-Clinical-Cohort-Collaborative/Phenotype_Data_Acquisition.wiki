N3C released phenotype v.3.0 on December 3, 2020. This version release includes a substantial change in how the N3C cohort is defined. This page provides additional information for analysts running phenotype 3.0. 

**Phenotype 3.0: What’s different?**

With Phenotype 2.2, you may have noticed your cohort sizes getting larger and larger each week you run the code. This is (unfortunately) due to more COVID cases, but also because more people are getting tested (and testing negative). We are getting to a point where the number of negative-test-patients is swamping the number of positive patients. Thus, phenotype 3.0 limits the number of negative test patients by randomly selecting a subset of this group to send to N3C.

Sounds simple enough, but there are two complexities: (1) We have chosen to demographically match the selected negative patients to the positive patients in your cohort at a ratio of 2:1—2 negative patients for every positive patient; and (2) The matched patients should be consistent from week to week, rather than re-selecting new negative matches for each case every week. In order for that logic to work, the phenotype script had to become much more complex.

**Sounds complicated. How do I know this thing is working?**

We have extensively tested this new code, but can always use more feedback. Obviously if the script crashes when you run it, you know you have a problem—but what if it runs successfully? The first few times you run it, you should do a gut check on the results by checking the following things:

*	At the end of a run, your N3C_COHORT table should have roughly 3x the number of patients as you have positive cases. Your number of positive cases (by our definition) can be determined in a number of ways, but the easiest is by running select count(*) from N3C_CONTROL_MAP where buddy_num = 1. If your N3C_COHORT table has significantly (hundreds, thousands) fewer patients than 3x the cases, there may be an issue to address.
*	When you export all the files as you usually do, check for empty files (that aren’t usually empty) or files with extremely low or extremely high file sizes.
*	Over the weeks, your cohort size should grow, but relatively slowly compared to the current pace. It’s a good idea to keep a rough idea of your cohort size over time (select count(*) from N3C_COHORT) so you can check this.

If you suspect something isn’t working, please come to office hours/file a GitHub issue/Slack us/etc. It’s really important that we know right away if changes need to be made.

**Important Notes for Running Phenotype 3.0**

*	The first time you run phenotype 3.0 you must manually drop your existing N3C_COHORT table. The design of that table has changed, so it can’t just be truncated—you must drop it. (Just the first time—then you never have to think of it again.) 

*	The N3C_CONTROL_MAP created in phenotype 3.0 must be maintained from week to week - do not drop or truncate this table. If you accidentally drop or truncate it, you will not be able to recreate it yourself (so please don’t try!)—just let us know if this happens, and N3C can securely transmit a copy of your prior week’s CONTROL_MAP table back to you so that you can reload it from CSV.

**Why can’t I recreate my N3C_CONTROL_MAP table if I drop it by accident?**

The controls that are matched with cases are selected using your RDBMS’s random number generator. Because of this, every time the query is run, you will get a different set of matches selected for each of your cases. We want the matched cases and controls to be consistent from week to week (with exceptions we’ve accounted for, like when a control later tests positive and becomes a case)—in order to do this, we have to store the matches in a table, and cannot rely on the database to be able to recreate its past selections. 

We have adjusted the extract script to dump out a copy of your N3C_CONTROL_MAP table with every payload, which is sent to us with the rest of your data. This means that we will always have a backup of your table available to send back to you if you need to recreate it. Don’t hesitate to ask us for it if you need it—we are happy to oblige.