# LACES 101 Part 2
**Rob Pollan**

Source Video: https://www.youtube.com/watch?v=_IFW-37xOrY&t=5724s

---

## Summary

LACES 101 Part 2 — compressed documentation notes

What this material is

Hands-on LACES training focused on:
	•	student grid use
	•	view setup
	•	column/header filtering
	•	saved and stacked searches
	•	NRS table navigation
	•	basic report use
	•	exporting filtered data

Part 2 assumes Part 1 / earlier data-entry training. It is positioned as practical system use rather than slide-based overview.

⸻

System role and operating model

LACES is used as a searchable operational database. The session emphasizes that:
	•	the student grid is the main working surface
	•	views determine which fields/columns are visible
	•	visible columns determine what can be quickly filtered from the grid
	•	searches persist until manually cleared
	•	fiscal-year filters affect what appears in the grid and in downstream searches/tables
	•	many counts in NRS tables are interactive and can be clicked to isolate underlying student groups

Training is structured around practical retrieval and cleanup of program data rather than record creation alone.

⸻

Core workflow areas covered

1. Access / training support
	•	Attendees are asked to identify themselves/program in chat for attendance credit.
	•	Training database can be used for practice.
	•	Users may alternatively follow along in their own program data.
	•	Canvas course contains guides, resources, PowerPoints, and later recordings.
	•	Recordings are cleaned up before posting.
	•	Some users may lack access to Canvas and need it sent manually.

2. Review items from prior training

Review topics referenced:
	•	accountability measures
	•	performance measures vs follow-up measures
	•	periods of participation (POP)
	•	intake/barriers to employment
	•	required barrier selection logic

Barrier-to-employment rule noted
At least one barrier must be reported from:
	•	cultural barriers
	•	English language learner
	•	low literacy levels

If student response is unclear or absent, staff still need to select at least one based on best judgment from the intake conversation. Trainer notes this is imperfect and sensitive, similar to SSN collection.

⸻

Student grid behavior

Grid structure

The student grid includes:
	•	columns determined by the current view
	•	interactive column headers
	•	filtering tools inside headers
	•	persistent search bars shown in green when active

Default view behavior
	•	Users can create/save a view and set it as default.
	•	The default view appears automatically on login.
	•	This is the main mechanism for standardizing what a user sees every session.

Current fiscal year default

On login, LACES defaults to current fiscal year filtering.
This means the grid initially shows only students who are:
	•	reportable individuals in the current fiscal year, or
	•	participants in the current fiscal year

To see all students ever entered:
	•	remove the current fiscal year filter by closing it

This filter materially affects search/report results and must be managed carefully.

⸻

View Manager workflow

Purpose

View Manager controls which fields appear in the student grid.

Key rules
	•	If a field is not in the view, it is not available as a visible column for header filtering.
	•	Available fields become selected fields.
	•	Selected fields become grid columns.

Setup steps described
	1.	Open View Manager from the View button or dropdown.
	2.	Use Copy rather than New when possible.
	•	Copy starts from an existing view
	•	New starts from scratch
	3.	Name the new view.
	4.	Add needed fields from available fields.
	5.	Reorder fields as needed.
	6.	Save.
	7.	Optionally set the view as default.

Operational implication

View configuration is foundational for:
	•	data review
	•	missing-value isolation
	•	repeatable oversight tasks
	•	customized exports

⸻

Column-header filtering logic

General behavior

Users can filter directly in column headers.
Common operators used:
	•	contains
	•	is equal to
	•	no value

Examples shown

Name searches
	•	Typing John in first-name header with contains returns names like Johnny
	•	Using is equal to restricts to exact match

Missing SSN search
Prerequisite:
	•	SSN must first be added to the view/grid

Method:
	•	go to SSN column
	•	do not enter text
	•	use filter option no value

Result:
	•	isolates students with missing SSN

Why this matters
Trainer states upcoming quarterly reporting will ask:
	•	number of students missing SSN
	•	percentage of students missing SSN

This makes missing-SSN filtering a reporting and data-quality task, not just a clerical task.

⸻

Search behavior and management

Persistent search state

All searches remain active until closed.
Searches appear as green bars.

Editing searches
	•	Use pencil icon on the active green search bar.
	•	Filters can be changed without rebuilding from scratch.

Accidental search recovery
	•	Close the mistaken search and rerun.

Stacked searches

Searches can be layered to progressively narrow a population.

Examples shown:
	•	previous fiscal year hours search
	•	then entry level filter
	•	then status filter
	•	then keyword filter

This is presented as a drill-down method for targeted analysis.

Save Search

Users can save complex searches for reuse.
Behavior:
	•	save under a custom name
	•	retrieve later under My Searches
	•	avoids rebuilding multi-step filtered logic

Operational use:
	•	recurring audits
	•	recurring monitoring populations
	•	repeated report prep

⸻

Search workflows shown

1. Hours-attended search for prior fiscal year populations

Purpose:
	•	isolate students with activity during a specific time period
	•	used instead of a dedicated “last fiscal year” toggle

Method:
	•	Searches panel → Hours → Hours Attended
	•	enter 0 hours
	•	set date range for prior fiscal year
	•	optionally limit by hours type

Important logic
Using >= 0 hours includes students with any recorded hours in the time period, including very low-engagement students.

Use cases
	•	previous fiscal year population retrieval
	•	quarter-over-quarter comparisons
	•	annual comparisons
	•	report support

2. Keyword search

Method:
	•	Add Search → Student Keyword
	•	set filter (contains / equal)
	•	enter keyword, e.g. SNAP, re-entry

Can be edited and stacked with other search criteria.

3. Custom string search

For locally configured fields:
	•	search via custom string 1 / 2 / 3 or similar
	•	exact route depends on how the program configured the custom field

Trainer notes users may need to experiment because custom configurations vary by program.

4. Hours since last assessment

Purpose:
	•	identify students due for post-test

Method:
	•	Add Search
	•	search for instructional hours since last assessed in subject area
	•	filter >= 40

Use case:
	•	alternative to standard post-test alerts
	•	post-testing coordination / assessment monitoring

5. Comment type search

Purpose:
	•	find students with COVID-related comment types

Method:
	•	Add Search → Comment Type
	•	filter contains
	•	search COVID

Can open student record to confirm:
	•	exact comment type
	•	actual comment entered

Use described:
	•	local and state-level monitoring of COVID impact on testing/program operations

⸻

NRS table logic

Access

Searches panel → NRS dropdown

Important behavior
	•	NRS tables are interactive
	•	clicking counts filters the student grid to the underlying group
	•	additional tables/searches can then be stacked on that subset

Fiscal year consistency requirement

When stacking tables:
	•	use the same fiscal year across the stacked tables
	•	otherwise data becomes inconsistent

Critical filter interaction

If current fiscal year filter remains active while searching prior-year NRS tables:
	•	counts will be artificially limited / distorted

Users should remove current fiscal year filtering first when working with prior-year tables.

⸻

NRS tables covered

Table 1 — participants by entering EFL, ethnicity, gender

Use:
	•	identify participant counts by instructional level and demographic breakdown

Interactive workflow shown:
	•	click a count for a level group
	•	then run additional analysis on that subset

Table 2 — participants by age, ethnicity, gender

Use:
	•	demographic slicing by age group plus race/ethnicity/gender

Example shown:
	•	isolate Hispanic/Latino males age 25–44
	•	then search within that group for SNAP clients

Table 3 — participants by program type and age

Breaks participants into:
	•	ABE (levels 1–4)
	•	ASE (levels 5–6)
	•	ESL
	•	IELCE
	•	IET-related subgroups where applicable

Use:
	•	participant counts by program type
	•	not described as a primary daily-use table, but useful for program composition review

Table 4 — performance table

Shown as a core performance table.
Fields discussed include:
	•	attendance hours
	•	number with at least one EFL gain
	•	secondary school diploma attainment
	•	separation before MSG
	•	still enrolled without MSG
	•	overall MSG rate / E&E reference

MSG logic stated
A student can get an MSG by:
	•	EFL gain, or
	•	GED / secondary credential attainment

Column G
Participants separated from the program before achieving MSG.

Column H
Participants still enrolled and without MSG.
Operational significance:
	•	these students may still be reachable for improvement before reporting cutoff
	•	described as funding-relevant

Column M
Used as a key “effective and efficient” measure:
	•	share of periods of participation with MSG

Table 4B — post-testing and gains among post-tested students

Key fields highlighted:
	•	Column B: number post-tested
	•	Column G: percent of post-tested students who made a gain

Use:
	•	monitor post-test coverage
	•	monitor gain yield among those post-tested
	•	can be run on specific demographic subsets

Table 5 — follow-up measures

Contains follow-up outcomes discussed in Part 1.
But trainer states it has not been reliably accurate for several years.

Reason given:
	•	data-match / confidentiality limitations
	•	inability to return individual-level median earnings data back into LACES
	•	some follow-up outcome handling occurs outside standard LACES table reliability

Current practice described:
	•	follow-up information is sent to programs through data match and manual outcomes
	•	reporting to programs uses those channels rather than relying fully on Table 5

Table 10 — correctional students

Use:
	•	correctional students do not appear in standard follow-up outcome logic like Table 5
	•	Table 10 isolates correctional participants and their MSG attainment

Possible follow-on workflow:
	•	isolate correctional students in Table 10
	•	then run demographic breakdown via Table 2

⸻

Reports

Access

Reports menu opens a separate report list.

Notes on report access
	•	access may vary by user role
	•	some users may not see certain reports

Reports specifically mentioned

Level Gains report
Purpose:
	•	shows all post-tested students
	•	includes gains by subject / whether gain occurred
	•	includes 0 when no gain occurred

Fields described:
	•	program/agency
	•	student name
	•	pre-test EFL
	•	student ID
	•	assessment date
	•	post-test assessment
	•	gain information

Use:
	•	monitoring all post-tested students
	•	reviewing observed gains / no-gain cases

Current Year Pre and Post Assessments
Purpose:
	•	compares pre-test and post-test in the student’s lowest subject area
	•	shows score movement
	•	indicates positive progress, no gain, or regression

Suggested use:
	•	instructional review
	•	teacher use for targeting instruction
	•	more granular than just gain/no-gain status

Hours after last assessment
Mentioned by attendee as useful.
Supports post-test timing oversight.

Class attendance reports
Mentioned by attendee as useful.

⸻

Export / custom reporting logic

No fully custom report builder described

Trainer says users cannot create arbitrary built-in reports in a formal sense.

Practical workaround

Users can create custom outputs by:
	1.	filtering the desired student set
	2.	configuring needed columns in View Manager
	3.	exporting the grid as CSV
	4.	formatting externally as needed

Operational implication

This allows ad hoc reporting for:
	•	low-performing groups
	•	demographic subgroups
	•	instructor/class subsets
	•	data-match file preparation
	•	leadership/support reporting

⸻

Class and staff-based filtering

Class-based filtering

Searches panel → Enrollments

Options:
	•	Class All Students
	•	any student ever in the class
	•	Enrolled Students
	•	currently active students in the class

Behavior depends on permissions:
	•	some users may see many classes
	•	some may only see their own

After class selection:
	•	student grid updates to the class population
	•	any table/search can then be run on that class

Use cases:
	•	teacher-level monitoring
	•	class performance review
	•	class-specific Table 4 / 4B analysis

Staff-based filtering

Searches panel → Enrollments → Staff

Can isolate students assigned to a staff member.

Caution:
	•	staff may share students
	•	teacher-level performance judged by staff assignment alone may be misleading
	•	class-based analysis may be more accurate for effectiveness review

⸻

Permissions / access dependencies

System behavior depends on role permissions.
Examples noted:
	•	some state staff cannot enter data into program records
	•	some users may not see all searches/reports/classes/staff
	•	role setup is controlled locally by director
	•	LiteracyPro can assist with role configuration if needed

Operational implication:
	•	missing features may reflect permission setup, not user error
	•	workflow design depends partly on access profile

⸻

Common issues / constraints highlighted

1. Searches remain active

Problem:
	•	users forget open searches
	•	later reports/searches look wrong

Fix:
	•	close old searches before new analysis

2. Current fiscal year filter skews historical work

Problem:
	•	prior-year tables/searches look too small or incorrect

Fix:
	•	remove current fiscal year filter before historical analysis

3. View setup limits usable filters

Problem:
	•	needed field not visible / searchable in header

Fix:
	•	add field in View Manager first

4. Custom field searches vary by program setup

Problem:
	•	search path for custom strings may not be obvious

Fix:
	•	use custom string search options aligned to local configuration
	•	test/adjust search terms as needed

5. Table 5 follow-up reliability is limited

Problem:
	•	incomplete/incorrect follow-up data inside LACES

Cause:
	•	confidentiality and data-match restrictions
	•	no individual-level earnings re-upload

6. Staff-level analysis can misattribute outcomes

Problem:
	•	students may be shared across staff

Fix:
	•	use class-level analysis when teacher/class performance needs clearer attribution

7. Report access may vary

Problem:
	•	some reports missing from user list

Fix:
	•	check role permissions with director

⸻

Reporting logic and downstream implications

Data quality tasks linked to reporting

Session repeatedly links system use to reporting integrity:
	•	missing SSNs affect quarterly reporting
	•	participant definitions affect NRS tables
	•	post-test timing affects gains visibility
	•	open vs separated/no-MSG populations affect funding-relevant performance
	•	follow-up outcome reporting is partly outside direct LACES table reliability

Monitoring populations emphasized

Users should be able to isolate:
	•	students missing SSN
	•	students with 40+ hours since last assessment
	•	demographic groups
	•	class groups
	•	program-type groups
	•	correctional students
	•	keyword-tagged subgroups
	•	still-enrolled/no-MSG students

This is consistent with recurring audit, testing coordination, and performance monitoring work.

⸻

Day-to-day use

Likely regular tasks from this session:
	•	log in and verify correct default view
	•	manage current fiscal year filter
	•	filter student grid by field values / missing values
	•	identify missing SSNs
	•	identify students due for post-test
	•	isolate class or staff populations
	•	search by keywords/comments
	•	save recurring searches
	•	export filtered lists when needed

⸻

Administrative / reporting use

Administrative uses shown:
	•	answer quarterly-report questions
	•	compare prior-year and quarter-based populations
	•	check post-testing coverage
	•	monitor MSG/EFL-gain performance
	•	analyze demographics of participant groups
	•	generate ad hoc CSV-based reports
	•	review class- or subgroup-level performance
	•	examine correctional-student performance separately

⸻

Data/process integrity concerns

Key integrity points:
	•	participant status depends on both hours and assessment presence
	•	at least one barrier must be selected from required categories
	•	view design affects data visibility and auditability
	•	stale searches can contaminate interpretation
	•	fiscal-year filters must be aligned with intended reporting period
	•	post-test monitoring requires attention to hours since last assessment
	•	local custom fields require consistent configuration/use to be searchable
	•	follow-up outcomes may require external/state-level validation channels beyond standard LACES tables

⸻

Most operationally important points
	•	LACES is driven by views, filters, and persistent searches; users need deliberate control of all three.
	•	Current fiscal year filtering is automatic and can distort historical work if not removed.
	•	Missing-data review is practical and field-specific; SSN missingness is explicitly tied to reporting.
	•	Hours-since-last-assessment searches support post-test coordination.
	•	NRS tables are interactive and can be used as drill-down tools, not just static summaries.
	•	Table 4 and 4B are central for monitoring MSG, post-testing, and gains.
	•	Table 5 follow-up measures are not fully reliable inside LACES; programs receive some outcomes through other channels.
	•	Save Search plus CSV export supports repeatable audits and custom operational reporting.
	•	Class-based filtering is generally more reliable than staff-only filtering when evaluating performance.
	•	Access to reports and functions depends on user role, so workflow capability is partially permission-dependent.