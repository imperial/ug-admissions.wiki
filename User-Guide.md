## Table view
The application table lists all applicants for the admissions cycle selected via the URL. Each applicant appears on its own row and these rows are sorted by ascending alphabetical order of last name (A -> Z). If an applicant has applied for multiple courses in the same admissions cycle (e.g. BEng Computing & MEng Joint Mathematics and Computing), they still appear with one row but the individual course applications can be visualised on the UG tutor form. 

The columns present in the table are _CID_, _UCAS Number_, _First Name_, _Last Name_, _Fee Status_, _Widening Participation_, _Next Action_ and _Reviewer_. More data for applicants and applications is stored but this is not visible in the table, only in the database itself.

The table's toolbar enables filtering by next action and/or reviewer. In these dropdowns, all possible options for the admissions cycle are listed. By using the search input on the toolbar, more fine-grained searches across any of the visible columns can be done.

## Scoring forms
There are 3 forms: _Admin Scoring_, _Reviewer Scoring_ and _UG Tutor_.
* Admin Scoring
  * Entry of age 16 and 18 exam types and scores. Optional assessments for motivation and extracurriculars between 0 and 10. Comments on exam performance and context can be entered here too.
  * Button always enabled, regardless of the next action
* UG Tutor
  * Assigning outcomes to individual applications: offer code, offer text and decision
  * Setting the next action of the application between 

## Data uploads

## Access control
Users must authenticate to the platform using their Imperial SSO with their full email address.

Any user for an admissions cycle can view its applications and statistics. On the contrary, if a user does not play any role in an admissions cycle, they will be denied access. For the most part, all users see the exact same content. The one exception is that all TMUA grades are hidden from reviewers to avoid introducing bias into their assessments.

Different types of user have different permissions according to the role they play in an admissions cycle.
* Admin
  * Editing the admin scoring form
  * Leaving comments on the UG tutor form
  * All data uploads: applications, TMUA scores, admin scoring and user roles
* UG Tutor
  * Leaving comments, assigning outcomes and setting next action on the UG tutor form
  * All data uploads: applications, TMUA scores, admin scoring and user roles
* Reviewer
  * Editing the reviewer scoring form