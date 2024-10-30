The schema can be accessed on dbdiagram.io at: https://dbdiagram.io/d/UG-Admissions-66f424e33430cb846c9a3823

The database schema is created using Prisma ORM which provides nice syntax for linking across tables. All the table definitions and associated enums are found in the `prisma/` directory.

There are 6 main tables:
- `Applicant`: personal data of an applicant.
- `Application`: data about an application and all external exam grades (GCSE-equivalent, A-Level equivalent, TMUA). Unique by `[admissionsCycle, cid]` so one applicant can have multiple applications across different admissions cycles.
- `InternalReview`: internal assessments from Imperial staff, including admin scores and reviewer scores. There is exactly one `InternalReview` for each application.
- `Comment`: comments left by admins and the UG tutor. Each comment belongs to an `InternalReview` and can be linked to its author in the `User` table.
- `User`: data about users of the system i.e. admins, reviewers and UG tutor.
- `Outcome`: data for the outcomes per degree code applied to, including offer code and texts used for UCAS.

![UG Admissions](https://github.com/user-attachments/assets/c3263ad0-6346-45e0-b57b-ba2b815ce48f)

DBML definition:
```
enum Gender {
  MALE
  FEMALE
  OTHER
}

enum FeeStatus {
  HOME
  OVERSEAS
  UNKNOWN
}

enum WP {
  YES
  NO
  NOT_CALCULATED
}

enum NextAction {
  ADMIN_SCORING_MISSING_TMUA
  ADMIN_SCORING_WITH_TMUA
  PENDING_TMUA
  REVIEWER_SCORING
  UG_TUTOR_REVIEW
  INFORM_CANDIDATE
  CANDIDATE_INFORMED
}

enum GCSEQualification {
  GCSE
  INDIAN_X
  MALAYSIAN
  SINGAPORE
  OTHER
}

enum AlevelQualification {
  A_LEVEL
  IB
  AP
  FRENCH_BACCALAUREATE
  MALAYSIAN
  SINGAPORE
  ROMANIAN
  OTHER
}

enum CommentType {
  NOTE
  CANDIDATE_CHANGE_REQUEST
  OFFER_CONDITION
  AMEND_OFFER
}

enum Decision {
  PENDING
  REJECT
  OFFER
}

enum DegreeCode {
  G400
  G401
  G700
  GG47
  G402
  G501
  G600
  G610
  GG14
  GG41
}

enum Role {
  UG_TUTOR
  REVIEWER
  ADMIN
  DEV
}


Table Applicant {
  cid String [primary key, ref: < Application.cid]
  ucasNumber String [not null, unique]
  gender Gender [not null]
  firstName String [not null]
  surname String [not null]
  preferredName String
  dateOfBirth DateTime [not null]
  email String [not null]
  primaryNationality String [not null]
}

Table Application {
  id Int [primary key]
  cid Int [not null]
  admissionsCycle Int [not null]
  entryYear Int [not null]
  applicationDate DateTime [not null] 
  wideningParticipation WP [not null]
  feeStatus FeeStatus [not null]
  tmuaScore Decimal
  gcseQualification GCSEQualification
  gcseQualificationScore Decimal
  aLevelQualification AlevelQualification
  aLevelQualificationScore Decimal
  extenuatingCircumstances String
  academicEligibilityNotes String
  nextAction NextAction [not null]
  reviewerId Int [ref: > User.id]

  indexes {
    (cid, admissionsCycle) [unique]
  }
}

Table User {
  id Int [primary key]
  admissionsCycle Int [not null]
  login String [not null]
  role Role [not null]

  indexes {
    (admissionsCycle, login) [unique]
  }
}

Table InternalReview {
  id Int [primary key]
  applicationId Int [not null, ref: - Application.id]
  motivationAdminScore Decimal 
  extracurricularAdminScore Decimal
  examComments String
  lastAdminEditBy String
  lastAdminEditOn DateTime 
  motivationReviewerScore Decimal 
  extracurricularReviewerScore Decimal
  referenceReviewerScore Decimal
  overallScore Decimal
  academicComments String
  lastReviewerEditOn DateTime
}

Table Outcome {
  id Int [primary key]
  cid String [ref: > Applicant.cid]
  admissionsCycle Int
  degreeCode Int
  decision Decision
  offerCode String
  offerText String

  indexes {
    (cid, admissionsCycle, degreeCode) [unique]
  }
}

Table Comment {
  commentNo Int [primary key]
  internalReviewId Int [not null, ref: > InternalReview.id]
  admissionsCycle Int [not null]
  authorLogin String [not null]
  text String [not null]
  madeOn DateTime [not null]
  type CommentType [not null]
}


Ref: Application.(admissionsCycle, cid) < Outcome.(admissionsCycle, cid)
Ref: User.(admissionsCycle, login) < Comment.(admissionsCycle, authorLogin)
```