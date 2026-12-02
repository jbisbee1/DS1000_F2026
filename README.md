# DS 1000-01: How Data Shape Our World (Fall 2026)
Course Material for DS1000: How Data Shape our World

## Table of Contents

1. [Overview](#overview)
2. [Required Applications](#required-applications)
3. [Evaluation & Responsibilities](#evaluation--responsibilities)
4. [Course Policies](#course-policies)
5. [Office Hours](#office-hours)
6. [Syllabus](#syllabus)
7. [Helpful Resources](#helpful-resources)
8. [Acknowledgements](#acknowledgements)

## Overview
Data science gives us powerful tools for learning about the world—but producing an analysis is not the same thing as producing trustworthy evidence.

This course introduces data science through a recurring question: **What should we believe, given the evidence in front of us?** Students learn how empirical questions become data, how analytical choices shape the answers we obtain, how to recognize alternative explanations and limitations, and how to communicate conclusions that are appropriately calibrated to the evidence.

The course has no prerequisites and assumes no prior programming or statistical experience. We use R and modern AI tools throughout the semester, but the primary goal is not to memorize syntax or learn to program without assistance. Instead, students learn to specify analytical tasks, use computational tools effectively, evaluate their output, and determine what conclusions the resulting evidence does and does not support.

There is no required textbook. Readings and other resources will be provided with individual topics and assignments. Students who want additional technical reference material may find the freely available [R for Data Science](https://r4ds.had.co.nz/introduction.html) useful throughout the semester.

Large language models (ChatGPT, Claude, or similar) are a required part of this course's workflow. Students are expected to have a free account with at least one such tool.

*[Back to ToC](#table-of-contents)*

## Required Applications

### Brightspace
This is the course management software used at Vanderbilt to support course learning. I will use this to post readings, lectures, assignments, and news for the course. I will post announcements and changes to the home page of the site; though I will always announce changes in class, please keep an eye out. *If a change to the syllabus or requirements is posted in the announcements on this site, you are responsible for those changes.*

Don't forget to download the related app, which is called Pulse, to your phone and set it to alert you if there are new content or announcements for the course.

**Respondus LockDown Browser** is required for all Daily Quizzes and Unit Tests, and is enabled directly through our Brightspace site. You must install it *before the first Daily Quiz on 8/31*. We will do a short practice run before the first graded assessment so day-of is not the first time you have used it.

### Campuswire
I have set up a Campuswire workspace for our use this semester to help us better communicate with each other and the TAs. You will need to create an account and join our workspace by following this link (posted on Brightspace). **The secret PIN can be found on the first announcement on Brightspace.** You are encouraged to adopt these [Slack etiquette tips](https://slack.com/blog/collaboration/etiquette-tips-in-slack).

Here is the list of channels you should see upon joining the Campuswire workspace:

- **Class feed**: A space to post questions and respond to other posts.

- **#announcements**: A space for all course announcements.

- **#general**: A space for you to share and discuss stories you've seen in the news or on social media that are relevant to our class.

- **Calendar**: A calendar containing class meetings, due dates, office hours, and other course events.

- **Files**: A space for course materials (**NOT USED. VISIT BRIGHTSPACE INSTEAD.**)

- **Grades**: A space for grades (**NOT USED. VISIT BRIGHTSPACE INSTEAD.**)

### GitHub
The course [`GitHub`](https://github.com/jbisbee1/DS1000_F2026) repository is the public home for course materials. It contains this syllabus, lecture slides, homework assignments, datasets, and other resources used throughout the semester.

You do **not** need to know how to use Git or GitHub to succeed in this course. Links to the materials you need will also be provided through Brightspace.

Lecture slides are posted as webpages so that you can review them in your browser. Source files are also available for students who want to inspect or modify the R code used to produce the examples.

*[Back to ToC](#table-of-contents)*

## Evaluation & Responsibilities

The assessment structure distinguishes **practice**, **component mastery**, **integration**, and **authentic application**. Homework is low-stakes and AI-enabled; Daily Quizzes and Unit Tests are completed independently in class under Respondus LockDown Browser; Evidence Debates and the Project Defense assess judgment, communication, and transfer.

The course grade is based on the following components:

- **Homework (5 pts):** Approximately 14 short, low-stakes assignments provide coached practice for the next independent assessment, alongside an ungraded practice homework before each Unit Test. AI use is expected and often explicitly required. Homework emphasizes specification, verification, and practice rather than unaided code production. Homework is graded primarily for completion and reasonable effort; your **best 10 assignments count, at 0.5 points each**.
- **Daily Quizzes (15 pts):** Approximately 20 very short, in-class checks occur at the end of instructional meetings. These assess the key reasoning from that day's lecture and activities and are completed without AI or internet access. Your **best 15 quizzes count, at 1 point each**.
- **Unit Tests (40 pts):** Five in-class, case-based assessments ask you to integrate several skills on an unfamiliar empirical problem. **All five Unit Tests count, at 8 points each.** Unit Tests emphasize reasoning from claims to evidence rather than memorizing R syntax.
- **Evidence Debates (25 pts):** Five structured evidence-adjudication exercises ask you to evaluate a factual claim as evidence is revealed, update your judgment, contribute to a team argument, and then submit an independent verdict about what the evidence actually supports. **All five Evidence Debates count, at 5 points each.**
- **Project & Defense (15 pts):** You work in a randomly assigned pair (with a few teams of three), formed at Evidence Debate 4. Teams develop and defend an empirical claim using a question, appropriate data, analysis, and a calibrated conclusion, and present it on a poster. AI use is expected and encouraged during project development, but the grade is based primarily on a live, in-class poster-session defense where you explain and defend the full chain from question to evidence to conclusion. See the rubric below.

### Homework: coached practice

Most instructional lectures are paired with a short homework assignment designed to provide coached preparation and practice for the analytical task. Approximately 14 graded homework assignments will be assigned during the semester; your **best 10 count**, each worth **0.5 points**, for **5 course points total**. Before each Unit Test there is also an **ungraded practice homework** that rehearses the test's reasoning; it is optional, but it is the best preparation for the test.

Homework is where you should use the resources available to a practicing data scientist. You may use **AI tools, your notes, course materials, classmates, and outside resources** unless an assignment specifically says otherwise. You are encouraged to use AI to generate or debug R code, explain unfamiliar syntax, propose analytical approaches, and critique your reasoning.

The goal is not to demonstrate that you can produce R code without assistance. The goal is to practice making good analytical decisions and to learn how to evaluate whether the code, analysis, and interpretation you receive are appropriate.

Homework is graded primarily for **completion and reasonable effort**, rather than for producing a single correct answer. Because only your best 10 homework scores count, ordinary missed assignments and occasional unsuccessful attempts are already built into the grading structure.

### The course workflow

Most instructional topics follow the same cycle:

**Homework → Lecture / Activity → Daily Quiz**

**Homework:** You prepare and practice with access to AI and other resources. The emphasis is on specifying what needs to be done, using tools effectively, checking their output, and interpreting the resulting evidence.

**Lecture / Activity:** We introduce or deepen an analytical problem and work through how to reason about it.

**Daily Quiz:** At the end of the class meeting, you complete a short independent check without AI or internet access. The quiz asks whether you understand the key reasoning from that instructional cycle—not whether you have memorized R syntax. Students with approved extended-time accommodations may continue working after the regular class period.

After several of these cycles, an **Assessment Day** begins with an Evidence Debate that provides collaborative synthesis of the unit, followed by an independent Unit Test that asks you to transfer the unit's skills to a new empirical problem.

### How the pieces fit together

**Homework = coached rehearsal.** You may use AI, notes, classmates, and outside resources to practice the analytical task.

**Daily Quiz = independent component check.** Can you independently perform the key reasoning move from today's instructional cycle?

**Unit Test = independent transfer.** Can you integrate several component skills to adjudicate an unfamiliar empirical case?

**Evidence Debate = judgment under disagreement.** Can you evaluate competing interpretations and decide what the evidence warrants?

**Project Defense = authentic synthesis.** Can you formulate, conduct, explain, and defend your own empirical analysis?

Letter grades are determined as per the standard Vanderbilt grading system, reproduced below:

- A: 94+
- A-: 90-93
- B+: 87-89
- B: 84-86
- B-: 80-83
- C+: 77-79
- C: 74-76
- C-: 70-73
- D+: 67-69
- D: 64-66
- D-: 60-63
- F: <60

### Project Defense Rubric (15 pts, graded per student)

The project is the culminating application of the course's recurring analytical workflow. Each team develops an empirical question, identifies and prepares appropriate evidence, conducts an analysis, evaluates competing explanations and limitations, and reaches a conclusion calibrated to what the evidence actually supports. The goal is not technical complexity for its own sake; a simple, well-justified analysis is stronger than a sophisticated analysis that does not answer the question.

Each team builds a poster from its Content Spec and submits it as a PDF on Brightspace by **12/5 at 11:59 PM**; a slide deck or interactive version, built from the same content, is optional. Defenses take place in class across two class periods. Each team presents **once**, on 12/7 or 12/9, at an assigned monitor and time (posted on Brightspace); the submitted files are loaded onto the monitor, so no laptop is needed. Each defense lasts about 10 minutes with one grader (the professor or a TA): a 2-minute team walkthrough followed by individual Q&A directed at specific students by name. Everyone on the team must be able to explain and defend the *entire* project, not just their own piece.

| Criterion | Points | Scored | What's being assessed |
| --- | ---: | :--- | --- |
| Question, concepts & evidence | 2 | Team | Is the empirical question clear? Do the data, variables, and operationalizations provide appropriate evidence for answering it? |
| Analytical choices & execution | 3 | Team | Are the comparisons or methods appropriate to the question, and was the analysis carried out correctly? |
| Interpretation & evidentiary reasoning | 3 | Team | Do the conclusions follow from the results? Can the team distinguish what the evidence shows from what it does not establish? |
| Limitations & alternative explanations | 2 | Team | Can the team identify meaningful weaknesses, measurement problems, uncertainty, confounders, or competing interpretations? |
| Individual command & defense | 4 | **Individual** | Can *this* student explain and defend any part of the project, including choices or analyses they did not personally implement? |
| Communication | 1 | Team | Is the empirical argument clear, coherent, and easy to follow? |
| **Total** | **15** | | |

**[How you will be graded: the full student guide to this rubric](https://www.jamesbisbee.com/DS1000_F2026/Project/defense_rubric.html)** describes each score level, the questions you may be asked, and how to prepare. A one-page **[printable rubric handout](https://www.jamesbisbee.com/DS1000_F2026/Project/defense_rubric_handout.pdf)** summarizes it.

A strong defense should be able to move clearly through the full empirical argument: **What are you trying to learn? → How did you turn that question into data? → What did you do? → What did you find? → What else could explain it? → What does the evidence warrant believing?**

If a team member is absent on their defense day, they receive a 5-minute makeup slot during office hours rather than the whole team rescheduling.

### Extra Credit

There are no individual extra-credit assignments in this course. The grading structure already provides flexibility for occasional missed or unsuccessful low-stakes work: only your best 10 Homework assignments and best 15 Daily Quizzes count toward your final grade. Any extra-credit opportunities offered to the class will be announced to and available to all students.

**Homework extra credit (EC 1–3).** Three optional homeworks help you make progress on your final project. Each one counts as one homework assignment, so it can make up for a homework you missed. Your best 10 homework scores still count, at 0.5 points each. They are graded for completion and reasonable effort, like the other homeworks, and they don't count toward the final project. Each student submits their own.

- [EC 1: From Sketch to Result](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_ec1_f2026.Rmd) (due 12/01): run your analysis, compare it with your EDB 5 sketch, and update your Content Spec.
- [EC 2: Stress-Test Your Result](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_ec2_f2026.Rmd) (due 12/04): run one check of your strongest alternative explanation.
- [EC 3: Defense Rehearsal](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_ec3_f2026.Rmd) (due 12/06): answer the grader's questions on your own and drill with the [DS 1000 Project Builder](https://chatgpt.com/plugins/Plugin_dfdbafdb0ebc8191869a4b5dfc67507a).

**Audience feedback (+1 on the Final Project).** On the defense day your team isn't presenting, fill out the [audience feedback form](https://github.com/jbisbee1/DS1000_F2026/blob/main/Project/audience_feedback_form.md) on Brightspace for at least two teams, before class ends. It's graded for completion. Teams see the feedback without your name, and it doesn't affect their grade.

**Course evaluation (+2 on the Final Project).** Upload a screenshot to Brightspace showing your name and that your DS 1000 course evaluation is marked Completed, by Wednesday 12/09, 11:59 PM. Don't include anything you wrote in the evaluation, which stays anonymous.

*[Back to ToC](#table-of-contents)*

## Course Policies

### Missed or Late Work

The course distinguishes between low-stakes recurring work, for which flexibility is built into the grading system, and major assessments, all of which count.

**Homework:** Approximately 14 graded assignments will be offered and only your best 10 count. Missed Homework normally does not require a makeup or extension.

**Daily Quizzes:** Approximately 20 quizzes will be administered and only your best 15 count. Missed quizzes receive a zero, but your lowest scores—including zeros from ordinary absences—are automatically dropped. Separate Daily Quiz makeups are therefore not normally offered.

**Unit Tests:** All five Unit Tests count. If you miss a Unit Test for an excused reason, contact the professor as soon as reasonably possible to arrange a makeup. When foreseeable, conflicts should be communicated in advance.

**Evidence Debates:** All five Evidence Debates count. Because they depend on in-class interaction, they cannot ordinarily be recreated outside class. Students who miss a debate for an excused reason will complete an individual evidence-adjudication makeup covering the same learning objectives.

Students experiencing prolonged illness, accommodations, religious observances, or other circumstances that extend beyond the flexibility built into the course should contact the professor so that appropriate arrangements can be made.

### Cell Phones, Laptops, Tablets, etc.

You are expected to bring a laptop to class. We will use laptops for in-class data activities, Evidence Debates, and Daily Quizzes and Unit Tests administered through Brightspace and Respondus LockDown Browser. Course materials can be accessed through Brightspace and the course GitHub site.

You are asked to silence your cell phone / tablet / smart watch before class begins.

### AI & Academic Honor Code

Students are assumed to have read and agreed with the Vanderbilt University Academic Honesty policy, found at URL: https://www.vanderbilt.edu/student_handbook/the-honor-system/

**Use of AI Tools.** Large language models such as ChatGPT, Claude, Copilot, and similar tools are standard tools in the data scientist's toolkit, and learning to use them critically is part of this course. Knowing what to ask, how to evaluate what an AI system produces, and how to recognize when its output is inappropriate or incorrect are skills you are expected to develop.

**Homework and project development:** AI use is expected and encouraged. You may use AI to generate or debug code, explain unfamiliar concepts or syntax, propose analytical approaches, critique interpretations, and explore alternatives. You remain responsible for evaluating everything the tool produces.

**In-class activities:** AI may be used when explicitly permitted or requested as part of the activity.

**Daily Quizzes and Unit Tests:** These are independent assessments completed without AI, internet access, notes, or other outside assistance under Respondus LockDown Browser.

**Evidence Debates:** These are also unaided assessments. You will work with classmates and with the evidence provided during class, but you may not use AI or outside internet resources. The purpose is to evaluate how *you* interpret evidence, revise judgments, and defend a conclusion.

**Project Defense:** AI may be used freely while developing the team project. The live defense, however, is unaided. Every student must be able to explain and defend the entire project—including analytical choices, code/output, limitations, and conclusions—without assistance from AI.

The guiding principle is simple: **AI may help you do the work, but it cannot replace your responsibility to understand and evaluate the work.**

Using AI or other unauthorized assistance during a Daily Quiz, Unit Test, Evidence Debate, or Project Defense is an academic integrity violation under Vanderbilt's Honor Code. The same applies to having someone else complete work on your behalf, falsifying results, or facilitating dishonesty by another student.

### Accommodations for Learning or Access Disabilities

This class respects and welcomes students of all backgrounds, identities, and abilities. If there are circumstances that make our learning environment and activities difficult, if you have medical information that you need to share with me, or if you need specific arrangements in case the building needs to be evacuated, please let me know. I am committed to creating an effective learning environment for all students, but I can only do so if you discuss your needs with me as early as possible. I promise to maintain the confidentiality of these discussions. If appropriate, also contact the Vanderbilt Student Access office to get more information about specific accommodations; please visit https://www.vanderbilt.edu/student-access/ as soon as possible to become registered and ensure that accommodations are implemented in a timely fashion. Requests for academic accommodations are to be made during the first three weeks of the semester, except for unusual circumstances.

### Illness / Attendance

If you are too ill to attend class, please do not come -- email the professor as soon as reasonably possible if you will miss a major assessment or if your absence extends beyond the flexibility built into the Homework and Daily Quiz policies (see [Missed or Late Work](#course-policies)). Lecture recordings are posted the evening following class, but recordings do not replace attendance for graded, in-class work.

I will be holding my office hours in-person in Commons #348, Wednesdays 10AM-12PM. Daniel Gormezano (TA) will hold office hours on Zoom on Tuesdays and Thursdays from 2-3PM. Please see either Campuswire or Brightspace for the Zoom link (which can't be shared on a public-facing github like this).

### If You Need Help

There are many things that you might be dealing with that can hinder your ability to succeed in this course, your college career, and your life. You might be struggling with illness, socioeconomic issues, or personal issues that make it hard to concentrate, to work, or to attend class. If any of these or other things begin to hinder your ability to do your best, you can reach out to the office of Student Care Coordination for programs, training, accommodations, and assistance (find more information or make an appointment here: https://www.vanderbilt.edu/carecoordination/). The Student Care Coordination can help guide you to whatever assistance you might need, whether it be short term or long term. *If you specifically need help or accommodation in this course due to your difficulties, please come meet with me so we can find a solution that allows you to succeed while being fair to others.*

### Mandatory Reporting

Title IX makes it clear that violence and harassment based on sex and gender are Civil Rights offenses subject to the same kinds of accountability and the same kinds of support applied to offenses against other protected categories such as race, national origin, etc. If you or someone you know has been harassed or assaulted, you can call the Project Safe 24-hour crisis/support hotline at 615-322-7233 and you can find a list of resources at Project Safe. You may also contact the University's Title IX Coordinator (615-322-4705) and you can find the appropriate contacts for resources and confidence here: https://www.vanderbilt.edu/title-ix/

As a faculty member, one of my responsibilities is to help create a safe learning environment on our campus, no matter their identity or circumstances. I also have a mandatory reporting responsibility. It is my goal that you feel able to share information related to your life experiences in classroom discussions, in your written work, and in our one-on-one meetings. I will seek to keep information you share private to the greatest extent possible. However, I must note that I am a representative of an institution that we want to make safer for all people, therefore I am a mandatory reporter. University faculty, many staff members, and some student leaders are required to report incidents of sexual assault, sexual harassment, dating violence, domestic violence, stalking, and child abuse, as well as any suspected discrimination (about age, race, color, creed, religion, ancestry, national or ethnic origin, sex/gender, sexual orientation, disability, genetic information, military status, familial status or other protected categories under local, state or federal law) to the University's Title IX Coordinator (615-322-4705), as required by University policy and state and federal law. If you disclose an experience of interpersonal violence and/or child abuse to me or to classmates with mandatory reporting, whether in class discussion, through a course assignment, or in private communication with me, your disclosure will be kept as private as possible but may not be able to be kept confidential.

### Diversity Statement

Data science is, at its core, about thinking creatively to answer challenging questions. Creative thinking requires exposure to different perspectives, which are themselves borne of diverse experiences. I value diversity in all its forms including age, ability or disability, ethnicity, national origin, race, religion, sex, gender, sexual orientation, and family and marital status. I expect that all students participating in this class will respect differences and strive to understand how other peoples' perspectives, behaviors, and worldviews may be different from their own.

### Religious Holidays

The observance of religious holidays (activities observed by a religious group of which a student is a member) and cultural practices are an important reflection of diversity. As your instructor, I am committed to providing equivalent educational opportunities to students of all belief systems. At the beginning of the semester, you should review the course requirements to identify foreseeable conflicts with assignments, exams, or other required attendance. If at all possible, please contact me within the first two weeks of the first class meeting to allow time for us to discuss and make fair and reasonable adjustments to the schedule and/or tasks.

*[Back to ToC](#table-of-contents)*

## Office Hours
* Prof. Bisbee: W 10AM-12PM in Commons #348
* TA OH: please see Campuswire calendar

All these can also be found on the Campuswire calendar, along with the Zoom links for those hosting their office hours remotely.

*[Back to ToC](#table-of-contents)*

## Syllabus

Class meets **Monday/Wednesday, 8:40-9:55 AM**. Dates below follow Vanderbilt's published 2026-27 academic calendar (classes 8/26-12/10; fall break 10/22-10/23; Thanksgiving break 11/21-11/29).

Most instructional meetings end with a short Daily Quiz on that day's lecture and activities. Each unit culminates in an **Assessment Day**: an Evidence Debate first provides collaborative synthesis and discussion, followed by an independent Unit Test on a different empirical case.

| Date | Session | Unit / Topic | Core Question | Homework | Assessment |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 08/26 | 1 | **Unit 1: From Claims to Evidence** — [How Do We Know What's True?](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_1_slides_f2026.html#1) | What evidence would let us evaluate a factual claim? | | **Daily Quiz 1** |
| 08/31 | 2 | [Questions → Data](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_2_slides_f2026.html#1) | How do concepts become variables and observations? | [HW 1](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_1_f2026.Rmd) due | **Daily Quiz 2** |
| 09/02 | 3 | [Know Your Variables](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_3_slides_f2026.html#1) | What does each variable actually measure and look like? | [HW 2](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_2_f2026.Rmd) due | **Daily Quiz 3** |
| 09/07 | 4 | [Prepare the Evidence](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_4_slides_f2026.html#1) | What decisions turn raw observations into defensible evidence? | [HW 3](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_3_f2026.Rmd) due | **Daily Quiz 4** |
| 09/09 | 5 | **Unit 1 Assessment Day** | What does the evidence warrant, and can you transfer the unit's skills to a new case? | | **Evidence Debate 1 + Unit Test 1** |
| 09/14 | 6 | **Unit 2: Relationships** — [Variables Together](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_5_slides_f2026.html#1) | How do we begin answering a question by putting variables together? | | **Daily Quiz 5** |
| 09/16 | 7 | [Describe the Relationship](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_6_slides_f2026.html#1) | What does the relationship between two variables actually look like? | [HW 4](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_4_f2026.Rmd) due | **Daily Quiz 6** |
| 09/21 | 8 | [What Else Could Explain It?](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_7_slides_f2026.html#1) | What alternative explanations could produce the relationship we observe? | [HW 5](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_5_f2026.Rmd) due | **Daily Quiz 7** |
| 09/23 | 9 | [Relationships in Practice](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_8_slides_f2026.html#1) | How do we put the pieces together to evaluate a relational claim? | [HW 6](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_6_f2026.Rmd) due | **Daily Quiz 8** |
| 09/28 | 10 | **Unit 2 Assessment Day** | What should we believe about a contested relationship? | | **Evidence Debate 2 + Unit Test 2** |
| 09/30 | 11 | **Unit 3: Uncertainty & Inference** — [Uncertainty I](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_9_slides_f2026.html#1) | How much should samples make us uncertain about conclusions? | | **Daily Quiz 9** |
| 10/05 | 12 | [Uncertainty II](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_10_slides_f2026.html#1) | What does a confidence statement actually justify? | [HW 7](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_7_f2026.Rmd) due | **Daily Quiz 10** |
| 10/07 | 13 | [Regression I](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_11_slides_f2026.html#1) | How can a model summarize a relationship? | [HW 8](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_8_f2026.Rmd) due | **Daily Quiz 11** |
| 10/12 | 14 | [Regression II](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_12_slides_f2026.html#1) | How do we interpret and evaluate regression evidence? | [HW 9](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_9_f2026.Rmd) due | **Daily Quiz 12** |
| 10/14 | 15 | **Unit 3 Assessment Day** | How should uncertainty and competing explanations affect what we believe? | | **Evidence Debate 3 + Unit Test 3** |
| 10/19 | 16 | **Unit 4: Models & Prediction** — [Prediction vs. Explanation](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_13_slides_f2026.html#1) | When is prediction the goal, and how does that change evaluation? | | **Daily Quiz 13** |
| 10/21 | 17 | [Classification I](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_14_slides_f2026.html#1) | How do we predict categories? | [HW 10](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_10_f2026.Rmd) due | **Daily Quiz 14** |
| *10/22-23* | | *Fall Break* | | | |
| 10/26 | 18 | [Classification II](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_15_slides_f2026.html#1) | How should classification performance be evaluated? | [HW 11](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_11_f2026.Rmd) due | **Daily Quiz 15** |
| 10/28 | 19 | [Clustering / Unsupervised Learning](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_16_slides_f2026.html#1) | What can we learn when groups are not supplied in advance? | [HW 12](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_12_f2026.Rmd) due | **Daily Quiz 16** |
| 11/02 | 20 | **Unit 4 Assessment Day** | How should we choose and evaluate predictive approaches? | | **Evidence Debate 4 + Unit Test 4** |
| 11/04 | 21 | **Unit 5: Text, AI & Judgment** — [Text as Data](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_17_slides_f2026.html#1) | How can unstructured text become evidence? | | **Daily Quiz 17** |
| *11/09* | | *Class cancelled (instructor illness)* | | | |
| 11/11 | 22 | [NLP / Sentiment](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_18_slides_f2026.html#1) | What do text measures capture, and what do they miss? | [HW 13](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_13_f2026.Rmd) due | **Daily Quiz 18** |
| 11/16 | 23 | [Misleading Claims & What Stays Human](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_lecture_19_slides_f2026.html#1) | How do data and AI systems produce misleading claims, and what should humans remain responsible for? | [HW 14](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_14_f2026.Rmd) due | **Daily Quiz 19** |
| 11/18 | 24 | **Unit 5 Assessment Day** | What should we believe when evidence itself is produced or interpreted by AI? | [Test 5 practice](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_test5_practice_f2026.Rmd) (ungraded) | **Evidence Debate 5 + Unit Test 5** |
| *11/23, 11/25* | | *Thanksgiving Break* | | | |
| 11/30 | 25 | [Project Development](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_project_development_slides_f2026.html#1) | Can your team build a defensible empirical argument from question to conclusion? | [EC 1](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_ec1_f2026.Rmd) due 12/01 *(extra credit)* | |
| 12/02 | 26 | [Project Workshop](https://www.jamesbisbee.com/DS1000_F2026/Lectures/ds1000_project_workshop_slides_f2026.html#1) | Can your team defend every step from question to conclusion? | [EC 2](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_ec2_f2026.Rmd) due 12/04, [EC 3](https://github.com/jbisbee1/DS1000_F2026/blob/main/Homeworks/ds1000_hw_ec3_f2026.Rmd) due 12/06 *(extra credit)*; **poster PDF due 12/05** | |
| 12/07 | 27 | Project Defenses (first half of teams) | Formulate, analyze, evaluate, and communicate your own empirical claim | | **Project Defense** |
| 12/09 | 28 | Project Defenses (second half of teams) | Formulate, analyze, evaluate, and communicate your own empirical claim | | **Project Defense** |

### Recurring analytical workflow

Across units, the technical tools change but the reasoning process remains stable:

**Claim / Question → Concepts → Operationalization → Unit of analysis → Understand the variables → Prepare the evidence → Choose an approach → Analyze → Evaluate → Communicate**

AI may assist with implementation during homework, activities, and project development. Independent assessments focus on whether you can judge what should be done, whether an analysis is appropriate, and what the resulting evidence does and does not support.

## Helpful Resources

### R and data analysis

[R for Data Science](https://r4ds.had.co.nz/introduction.html)

[RStudio Cheat Sheet: Data Wrangling](https://www.rstudio.com/wp-content/uploads/2015/02/data-wrangling-cheatsheet.pdf)

[RStudio Cheat Sheet: ggplot2](https://github.com/rstudio/cheatsheets/raw/master/data-visualization.pdf)

[R Graphics Cookbook](http://www.cookbook-r.com/Graphs/)

[Full collection of RStudio cheat sheets](https://www.rstudio.com/resources/cheatsheets/)

[Tidymodels Resources](https://www.tidymodels.org/learn/)

### AI tools

AI-specific resources and guidance will be provided with relevant assignments and course activities.

### Evaluating evidence

Additional resources on measurement, interpretation, uncertainty, and evaluating empirical claims will be provided with relevant units.

*[Back to ToC](#table-of-contents)*

## Acknowledgements
The contents of this course and of my teaching pedagogy are influenced and inspired by:
* Emily Hencken Ritter, Vanderbilt University
* Andrew Princep, MarketWatch & Oxford University
* Josh Clinton, Vanderbilt University
* William Doyle, Vanderbilt University
* Matthew Salganik, Princeton University

This course is modeled on the course of the same name, taught by Professors Josh Clinton and William Doyle in the spring of 2022 at Vanderbilt University. The lectures on data science & ethics are inspired by content prepared for the Summer Institutes for Computational Social Sciences ([SICSS](https://sicss.io/about)), and by presentations on machine learning and ethics prepared by Andrew Princep ([@AJPrincep](https://twitter.com/AJPrincep)). The syllabus is heavily inspired by [Emily Hencken Ritter](https://www.emilyhenckenritter.com/)'s syllabi for PSCI 3270, Politics of Human Rights.

*[Back to ToC](#table-of-contents)*
