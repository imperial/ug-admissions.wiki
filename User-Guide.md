# Homepage
Users must login via Imperial SSO to access the homepage and any other page. The homepage lists all the admissions cycle the user plays a role in. There are two main views which can be accessed via links, the application table page and statistics page.

# Application table
The application table lists all applicants for the admissions cycle selected via the URL. Each applicant appears on its own row and these rows are sorted by ascending alphabetical order of last name (A -> Z). If an applicant has applied for multiple courses in the same admissions cycle (e.g. BEng Computing & MEng Joint Mathematics and Computing), they still appear with one row but the individual course applications can be visualised on the UG tutor form. 

The columns present in the table are _CID_, _UCAS Number_, _First Name_, _Last Name_, _Fee Status_, _Widening Participation_, _Next Action_ and _Reviewer_. More data for applicants and applications is stored but this is not visible in the table, only in the database itself.

The overall reviewing state of an application is marked by its next action field, an ordered enum which progresses as follows: _Admin Scoring Missing TMUA_ → _Admin Scoring With TMUA_ → _Pending TMUA_ → _Reviewer Scoring_ → _UG Tutor Review_ → _Inform Candidate_ → _Candidate Informed_. The next action pipeline is structured as branching so an admin can score an application with or without TMUA grades but progression to _Reviewer Scoring_ and beyond is blocked until TMUA grades are present. The diagram beneath depicts how the state of an application changes according to actions.
![Next action flowchart](https://github.com/user-attachments/assets/896cc76f-230f-41b9-8fd4-9922ba75a7ec)

The table's toolbar enables filtering by next action and/or reviewer. In these dropdowns, all possible options for the admissions cycle are listed. By using the search input on the toolbar, more fine-grained searches across any of the visible columns can be done. By clicking on a column name, the rows are sorted alphanumerically. The direction of the sort (ascending vs descending) can be toggled and is indicated by an arrow symbol.

Applications are distinguished by their admissions cycle so an applicant can apply in multiple years and all of their individual applications are maintained and kept separate.

## Scoring forms
There are 3 forms: _Admin Scoring_, _Reviewer Scoring_ and _UG Tutor_.
* Admin Scoring
  * Entry of age 16 and 18 exam types and scores. Optional assessments for motivation and extracurriculars between 0 and 10. Comments specific to exams can be entered here too.
  * Button always enabled, regardless of the next action. Available to both admins and UG tutors.
  * Functionally equivalent to uploading admin scoring via CSV (described in Data uploads) 

* Reviewer Scoring
  * Entry of motivation, admin and reference scores (all real numbers in range 0.0 - 10.0)
  * Button only enabled when the next action is at or beyond _Reviewer Scoring_. Only editable by the assigned reviewer.

* UG Tutor
  * Assigning outcomes to individual applications: offer code, offer text and decision and setting the next action of the application to one of _UG Tutor Review_, _Inform Candidate_ and _Candidate Informed_.
  * Leaving comments of different types.
  * Button always enabled, regardless of the next action. Comments are available to admins and all functionality is available to UG tutors.


All forms highlight the candidate's name and UCAS number at the top. The Admin Scoring and UG Tutor Forms display TMUA grades for reference but these are hidden from any user with role _Reviewer_ to avoid introducing bias into their evaluations.


## Data uploads
There are 4 types of data uploads, all of which require CSV files in a specific format to be uploaded. Examples for each data upload are present in the `/public `directory.
* Application: entering data of an applicant and their application(s)
  * Columns: `Entry term,College ID (Applicant) (Contact),UCAS ID (Applicant) (Contact),First name (Applicant) (Contact),Last name (Applicant) (Contact),Nationality (Applicant) (Contact),Programme code (Programme) (Programme),Programme,Academic level,Primary email address (Applicant) (Contact),Minors flag,Fee status,WP flag,On hold reason,Second choice,Gender (Applicant) (Contact),Date of birth (Applicant) (Contact),Sent to department,Academic eligibility notes,Extenuating circumstances,Extenuating circumstances notes,Preferred first name,In Care,In care duration,Disability flag,otherNationality,TMUA Paper 1 Score,TMUA Paper 2 Score,TMUA Overall Score`
* TMUA Scores: providing TMUA scores to applications (which must already exist!)
  * Columns: `CID,Admissions Cycle,Paper 1 Score,Paper 2 Score,Overall Score`
* Admin Scoring: completing admin scoring to applications (which must already exist!). Functionally equivalent to filling in the admin scoring form on the UI.
  * Columns: `CID,Admissions Cycle,Age 16 Qualification Type,Age 16 Qualification Score,Age 18 Qualification Type,Age 18 Qualification Score,Motivation Score,Extracurricular Score,Exam Comments`
* User Roles: assigning roles to users for admissions cycles
  * Columns: `Admissions Cycle,Email,Role`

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


# Statistics
The statistics page provides a simple overview of a designated application cycle. It lists the total number of applications, offers made and rejections. An interactive bar chart visualises how many applications are in each stage of the pipeline, dictated by field next action.