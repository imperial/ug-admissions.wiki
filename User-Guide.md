## Table view
The application table lists all applicants for the admissions cycle selected via the URL. Each applicant appears on its own row and these rows are sorted by ascending alphabetical order of last name (A -> Z). If an applicant has applied for multiple courses in the same admissions cycle (e.g. BEng Computing & MEng Joint Mathematics and Computing), they still appear with one row but the individual course applications can be visualised on the UG tutor form. 

The columns present in the table are _CID_, _UCAS Number_, _First Name_, _Last Name_, _Fee Status_, _Widening Participation_, _Next Action_ and _Reviewer_. More data for applicants and applications is stored but this is not visible in the table, only in the database itself.

The table's toolbar enables filtering by next action and/or reviewer. In these dropdowns, all possible options for the admissions cycle are listed. By using the search input on the toolbar, more fine-grained searches across any of the visible columns 

## Scoring forms

## Data uploads

## Access control
Users must authenticate to the platform using their Imperial SSO

Any user for an admissions cycle can view its applications and statistics. However, if a user does not play any role in an admissions cycle, they will be denied access.


### Permissions
Different types of user have different permissions according to the role they play in an admissions cycle.
* Admin
  * Editing the admin scoring form
  * Leaving comments on the UG tutor form
  * All data uploads: applications, TMUA scores, admin scoring and user roles
* UG Tutor
* Reviewer