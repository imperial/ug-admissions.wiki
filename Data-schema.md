The schema can be accessed on dbdiagram.io at: https://dbdiagram.io/d/UG-Admissions-66f424e33430cb846c9a3823

The database schema is created using Prisma ORM which provides nice syntax for linking across tables. All the table definitions and associated enums are found in the `prisma/` directory.

There are 6 main tables:
- `Applicant`: personal data of an applicant.
- `Application`: data about an application and all external exam grades (GCSE-equivalent, A-Level equivalent, TMUA). Unique by `[admissionsCycle, cid]` so one applicant can have multiple applications across different admissions cycles.
- `InternalReview`: internal assessments from Imperial staff, including admin scores and reviewer scores. There is exactly one `InternalReview` for each application.
- `Comment`: comments left by admins and the UG tutor. Each comment belongs to an `InternalReview` and can be linked to its author in the `User` table.
- `User`: data about users of the system i.e. admins, reviewers and UG tutor.
- `Outcome`: data for the outcomes per degree code applied to, including offer code and texts used for UCAS.

![image](https://github.com/user-attachments/assets/1cb45eae-246f-4601-b068-45140fd2f69b)