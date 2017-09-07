Users will use github account for authentication
_It could be cool is the quizzes are stored in GH_

Cohort / class: cohort may be a bit too DL specific of a name
Cohort should track start date, so questions can track when they are assigned.

Organization: if the plan is to make the system white label we should add organization from the beginning

Roles
* Student: can take quizzes
* Editor: can create questions
* TA: can deliver quiz
* Instructor: can assemble questions into a quiz and administer quiz
* Can assign students to a cohort
* Admin: can add users to system and assign roles

The questions should be able to several data types
Code snippet (string with syntax coloring using highlight.js)
* String. Basic questions
* Image. Diagrams store just url
* Video store just url, but detect type and know how to render it
* Future implementation should support runnable code

**Quiz: A collection of questions**
* Should be either predefined or ad-hoc.
* Quizzes should be reviewable for pass rate at individual, cohort, all levels
* Quizzes should be allowed to show results immediately to the student upon completion, or released by the instructor, to facilitate discussion.

**Questions:**
* Category: JS fundamentals, SQL, Node
* Sub-category: Array functions, Postgres SELECT, callbacks
* Questions should be reviewable for pass rate at individual, cohort, all levels.

**Views:**
* Student:
  * List view quizzes - quiz name, category, grade, date taken
  * Detail view quiz - list of questions and specific student pass/fail
  * Detail view question - Review the question, what answer was selected and what was the correct answer.

* Cohort:
  * List view of quizzes - quiz name, category, grade, date taken
  * Detail view quiz - list of questions and cohort overall quiz pass rate
  * Detail view question - Review the question, and show cohort pass rate of question

* Instructor:
  * List view of cohorts
    * Instructors should be able to is active quizzes and have an indicator when all students are done.
  * List view of quizzes
  * List view of questions
  * List view of students	
