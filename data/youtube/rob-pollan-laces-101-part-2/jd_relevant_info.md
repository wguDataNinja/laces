LACES Information Relevant to the Assessment & Data Coordinator Role

Purpose of this document

This document captures practical LACES knowledge that is relevant to an Assessment & Data Coordinator role responsible for assessment oversight, post-test monitoring, data integrity, reporting readiness, and staff support.

⸻

1. LACES is an operational monitoring system, not just a data-entry database

LACES supports daily operational work in several areas:
	•	student assessment tracking
	•	post-test monitoring
	•	measurable skill gain monitoring
	•	required-field audits
	•	subgroup analysis
	•	NRS performance review
	•	report preparation
	•	export-based ad hoc reporting

Effective use depends on being able to define the right student population, interpret counts correctly, manage filters carefully, and export usable lists for follow-up.

⸻

2. Participant status drives many reporting counts

A participant is a student with:
	•	12 or more instructional hours
	•	and a pre-test or assessment on file

This matters because many NRS tables are based on participants, not all enrolled students. If someone is enrolled but does not meet the participant definition, they may not appear in participant-based reporting tables.

Key implication:
	•	count discrepancies may reflect participant rules, not missing data or system error

⸻

3. Students due for post-test can be identified directly in LACES

A practical way to identify students likely due for post-test is to search for:
	•	Instructional Hours Since Last Assessed in Subject Area
	•	filter: greater than or equal to 40

This isolates students who may have had enough instructional time since their last assessment to be ready for post-testing.

Operational uses:
	•	building post-test queues
	•	creating recurring due-for-post-test lists
	•	supporting scheduling and proctoring decisions
	•	monitoring assessment follow-through across programs

This should be treated as an ongoing monitoring workflow, not a one-time search.

⸻

4. Table 4B is the main post-testing performance table

Table 4B is used to monitor post-testing volume and gain performance among post-tested students.

Key fields:
	•	Column B = number of participants who were post-tested
	•	Column G = percent of post-tested students who made a gain

This table helps separate two different issues:
	•	whether students are getting post-tested
	•	whether post-testing is producing gains

That distinction is important because a program can have:
	•	low post-test coverage
	•	low gains among post-tested students
	•	or both

For assessment oversight, Table 4B is one of the most useful tables for identifying where the issue is.

⸻

5. Table 4 is a core performance and intervention table

Table 4 includes performance information related to measurable skill gains and student status.

It includes items such as:
	•	participant counts
	•	attendance hours
	•	students earning at least one EFL gain
	•	students attaining a secondary school diploma
	•	students separated before MSG
	•	students still enrolled without MSG

Especially important fields:
	•	Column G = participants separated before earning MSG
	•	Column H = participants still enrolled and without MSG

Column H is especially useful because it identifies students who are still active and may still be able to earn an outcome before reporting deadlines. That makes Table 4 useful not only for reporting but also for intervention planning.

Practical uses:
	•	identifying students still “in play”
	•	reviewing outcome opportunities before deadlines
	•	targeting follow-up by class, subgroup, or program

⸻

6. Current Fiscal Year filtering is automatic and can distort analysis

LACES automatically applies a Current Fiscal Year filter on login.

This means the student grid initially reflects only students who are reportable individuals or participants in the current fiscal year.

Important consequence:
	•	if prior-year analysis is run while the Current Fiscal Year filter is still active, counts may be artificially low or incomplete

Best practice:
	•	remove the Current Fiscal Year filter before running prior-year tables or historical comparisons

This is a common source of inaccurate analysis and should be checked before doing any reporting across time periods.

⸻

7. Searches persist until manually cleared

LACES keeps searches active until they are manually removed.

Visible behavior:
	•	active searches appear as green bars
	•	multiple searches can stack
	•	later searches and tables run against whatever filters are still open

Operational risk:
	•	forgotten searches can cause counts, lists, and reports to look incorrect
	•	users may not realize that a prior search is still limiting results

Best practice:
	•	review active searches before running reports
	•	clear old filters before switching tasks
	•	treat search cleanup as part of normal workflow hygiene

This is especially important when moving between:
	•	current-year and prior-year analysis
	•	subgroup review and full-population review
	•	post-test lists and reporting tables

⸻

8. View Manager supports data audits and recurring oversight

View Manager determines which fields appear as columns in the student grid.

Why that matters:
	•	visible columns can be filtered directly
	•	fields not in the view are harder to audit quickly from the grid

Typical workflow:
	•	copy an existing view
	•	add needed fields
	•	reorder columns
	•	save the view
	•	optionally set it as default

Operational use:
	•	building audit-friendly views
	•	supporting recurring data review
	•	preparing the grid for export
	•	making missing-data checks faster

A well-designed view makes ongoing oversight much easier.

⸻

9. Missing-data review is part of reporting readiness

Required-field audits are an operational reporting task, not just clerical cleanup.

Example workflow:
	•	add SSN as a visible field in the student grid
	•	filter the SSN column by No Value
	•	isolate students with missing SSNs

This kind of review is useful because required reporting may ask for:
	•	how many students are missing a field
	•	what percentage of students are missing that field

Broader implication:
	•	routine audits for missing required data should be part of standard workflow
	•	required-field completeness affects external reporting and compliance readiness

Likely audit targets include:
	•	SSNs
	•	assessment status
	•	intake-required fields
	•	other required identifiers or compliance fields

⸻

10. Saved searches support repeatable monitoring workflows

After building a search, it can be saved and reused through My Searches.

This is especially useful for multi-step or recurring searches.

Good recurring use cases:
	•	students due for post-test
	•	missing required-field populations
	•	prior-year comparison groups
	•	still-enrolled/no-MSG students
	•	class-specific monitoring groups
	•	special-population review

Benefits:
	•	reduces time spent rebuilding the same logic
	•	supports consistent oversight
	•	makes recurring audit routines easier to standardize

Saved searches are especially helpful in roles that require repeated monitoring across programs and reporting periods.

⸻

11. NRS tables are interactive drill-down tools

NRS tables are not just summaries. Many counts can be clicked to isolate the underlying students.

General workflow:
	1.	open an NRS table
	2.	click a subgroup count
	3.	the student grid updates to that subgroup
	4.	run another table or another search on that subset

Useful pattern:
	•	use Table 1 or Table 2 to define a subgroup
	•	then use Table 4 or Table 4B to evaluate performance for that subgroup

This allows drill-down analysis such as:
	•	demographic subgroup performance
	•	gain performance for a selected population
	•	post-testing review by subgroup
	•	correctional student subgroup analysis
	•	class or program-type comparison

This makes LACES useful for targeted performance questions, not only whole-program reporting.

⸻

12. Hours-based searches can help isolate prior-year populations

A practical way to isolate students associated with a prior fiscal year is to use an Hours Attended search.

General method:
	•	search Hours Attended
	•	enter 0 hours
	•	set the date range for the fiscal year of interest

Why 0 hours is useful:
	•	it includes students with any presence during that period
	•	that can include students with very low engagement, including intake-only cases

Operational uses:
	•	prior-year retrieval
	•	quarter-over-quarter comparisons
	•	annual population comparisons
	•	report preparation

This can be useful when there is no simpler built-in toggle for the population needed.

⸻

13. Class-based review is often more accurate than staff-based review

LACES can filter populations by class or by staff member.

Important caution:
	•	staff-based analysis can be misleading if students are shared across instructors

Because of that, class-based analysis may provide cleaner attribution when reviewing:
	•	classroom performance
	•	post-testing follow-through
	•	gains by instructional group
	•	class-level intervention opportunities

This is especially relevant when providing data back to instructional teams.

⸻

14. Permissions affect what users can see and do

User roles can affect access to:
	•	searches
	•	classes
	•	staff lists
	•	reports
	•	data-entry functions
	•	other workflow options

Operational implication:
	•	if a function or report is missing, it may be a permissions issue rather than a user error

This matters for:
	•	staff training
	•	troubleshooting
	•	supporting administrators
	•	coordinating role-based access

Workflow planning should account for the fact that different users may not have the same LACES experience.

⸻

15. Reports worth knowing

Level Gains Report

Useful for reviewing post-tested students individually.

Can include:
	•	student name
	•	pre-test EFL
	•	student ID
	•	assessment date
	•	post-test assessment used
	•	gains made
	•	zero if the student post-tested but did not gain

Useful for:
	•	student-level gain review
	•	identifying no-gain post-tests
	•	examining assessment patterns in detail

⸻

Current Year Pre and Post Assessments report

Useful for reviewing score movement, not just gain status.

Can show:
	•	pre-test score
	•	post-test score
	•	scale-score change in the student’s lowest subject area

Useful for:
	•	understanding degree of progress
	•	identifying regression or flat performance
	•	giving instructors more detailed information than simple gain/no-gain counts

⸻

Hours After Last Assessment

Useful for:
	•	post-test oversight
	•	identifying students who may be due for reassessment

⸻

Class attendance reports

Useful for:
	•	classroom monitoring
	•	attendance-based review
	•	instructor support
	•	follow-up planning

⸻

16. Built-in custom reporting is limited, so export is part of normal workflow

LACES does not function as a full custom report builder for every reporting need.

Practical workaround:
	1.	build the needed student population through searches or NRS tables
	2.	configure the student grid using View Manager
	3.	export the grid as CSV
	4.	format or analyze the output outside LACES

Operational implication:
	•	CSV export is part of the real reporting workflow
	•	ad hoc reporting depends on good filters plus good views

This is useful for:
	•	dashboard prep
	•	funder requests
	•	subgroup analysis
	•	custom operational lists
	•	classroom and program review

⸻

17. Table 5 follow-up measures should be used cautiously

Table 5 is intended to show follow-up outcomes such as:
	•	employment
	•	postsecondary entry
	•	median earnings
	•	related follow-up measures

Important limitation:
	•	these measures may not always be fully reliable inside LACES because of confidentiality constraints, data-match limitations, and the fact that some follow-up data may not return at the student-record level

Operational implication:
	•	users should know Table 5 exists
	•	but should not assume it is always the definitive source for all follow-up measures inside the system

This matters in any role touching federal or state reporting where outcome interpretation needs caution.

⸻

18. Table 10 is relevant for correctional student reporting

Table 10 focuses on correctional students.

It can be used to review:
	•	correctional participant counts
	•	measurable skill gain outcomes for correctional students

This is especially useful when working with:
	•	correctional education populations
	•	GED administration in correctional settings
	•	special-population performance review

Correctional students may not appear in reporting logic in exactly the same way as the general student population, so Table 10 is an important specialized table.

⸻

19. Intake and compliance fields may require judgment and consistency

Some intake fields are compliance-sensitive and may need to be completed even when student responses are incomplete or imperfect.

Operational implication:
	•	intake consistency affects data quality
	•	required barrier and demographic fields can affect downstream reporting
	•	programs may need corrective support to make sure registration and intake practices are aligned

This is relevant for any role that touches:
	•	registration consistency
	•	WIOA-related data entry
	•	corrective support to program leads
	•	reporting readiness

⸻

20. Most important LACES knowledge to retain

If only the highest-value points are retained, they should be these:
	1.	A participant is someone with 12+ hours and an assessment on file.
	2.	Students due for post-test can be found with Instructional Hours Since Last Assessed in Subject Area ≥ 40.
	3.	Table 4B is the main table for post-testing coverage and gains among post-tested students.
	4.	Table 4 is a key table for MSG monitoring, especially students still enrolled without MSG.
	5.	The Current Fiscal Year filter can quietly distort historical analysis if not removed.
	6.	Searches persist until manually cleared and can produce misleading results if forgotten.
	7.	View Manager affects how quickly required fields can be audited and exported.
	8.	Missing-data checks are part of reporting readiness, not just cleanup.
	9.	Saved searches are important for recurring monitoring workflows.
	10.	NRS tables can be used as drill-down tools, not just static summaries.
	11.	Class-based analysis is often cleaner than staff-based analysis.
	12.	CSV export is a standard workaround for ad hoc reporting.
	13.	Table 5 follow-up measures may have reliability limits inside LACES.
	14.	Table 10 is important for correctional student analysis.

⸻

21. Practical functions this knowledge supports

Taken together, this information supports four recurring functions:

Assessment monitoring
	•	identifying students due for post-test
	•	tracking post-test coverage
	•	reviewing testing status by subgroup, class, or program

Data integrity auditing
	•	reviewing missing required fields
	•	checking participant-defining data
	•	catching filter-related count errors
	•	monitoring registration and intake completeness

Performance analysis
	•	reviewing MSG status
	•	isolating students still recoverable for outcomes
	•	comparing subgroup or class performance
	•	monitoring gains among post-tested students

Reporting support
	•	preparing clean filtered populations
	•	exporting custom CSVs
	•	supporting dashboards and funder reporting
	•	distinguishing reliable from caution-required tables

⸻

Bottom line

The most useful way to think about LACES in this role is as a system for:
	•	finding the right students
	•	monitoring assessment timing
	•	checking data completeness
	•	understanding who counts in reporting
	•	identifying students who may still produce outcomes
	•	exporting clean, usable data for action and reporting

This is what makes it relevant to assessment coordination, compliance, and student success work.