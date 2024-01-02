Semesters, Courses, and Groups are the three main structures for organizing groups of students.  All three can be used concurrently, and each have slightly different uses, as explained below.  Badges can also be used to group student, but badges are not covered in this article

When a student joins a course, they must select a [Semester](#Semesters), [Group](#Group), and [Course](#Courses).

## Semesters

A Semester is used to group students in time; it has a start date and an end date.  Unlike Courses and Groups, a semester is only used once, and there can never be more than one active semester at a time. When a semester if over, it should be closed, and a new semester should be created for a new period of time.  This indicates the end of a course (or group of courses) or school year, or training period, etc.. If you are using the optional [[Mark Calculations]] feature, then accurate semester dates are needed to calculate a student's current percentage mark, 

### The Default Semester

...

### Creating a new Semester

_Admin > Semesters_

New decks come pre-loaded with a single Semester, which is active by default.   If you are using the "[[Mark Calculations]]" feature of bytedeck, then you will need to edit the default Semester to use the correct First and Last day.  When editing a Semester, you will see a button "[[via Admin]]" that will allow you to enter dates that you want excluded in the [[mark calculations]].

When an active Semester is closed:
* all announcements are archived (they are moved to the Announcements page's Archive tab and are no longer visible to students)
* any in-progress submissions are deleted (the site won't let you close an active semester if it has quests awaiting approval, you will need to either approve the, or return them before closing the semester)
* all students will have their final XP recorded for the course.  This number will appear on their profile under their list of courses.

### Closing the Active Semester

...

## Blocks

_Admin > Blocks_

Blocks are used to group cohorts of students together under a teacher.  

Each block is assigned a teacher, which allows for multiple teachers to teach the same courses together, on the same deck.

In a high school context, you might create a block for each period that you teach, for example, "A" Block and "B" Block, etc.  There are more creative and collaborative was to use blocks, however.  For example, different teachers at different school could teach using a shared deck.

A teacher will only see submissions in their Quest Approvals tab from students that have a course in a "block" where they are the current teacher. This is indicated by the "My Blocks" button at the top of the Quest Approval page. To see submissions from all Blocks, click the "All" button.

If you don't need this feature, you can delete all the Blocks except one and rename it "default" or something similar.

## Courses

_Admin > Courses_

A course is used to group students based on the content that should be available to them.  Courses can be used as a prerequisite for badges and quests.

To add a course as a prerequisite for a badge or quest, you will need to edit them [[via Admin]]:
1. Click the Edit button on the quest
2. Click the Via Admin button
3. Scroll to the bottom Prereqs section:
4. Under "Type of Preprequisite" choose "course"
5. In the next field, Prerequisite, start typing in the name of the course and select the one you want
6. Selecting NOT means that this quest or badge will only be available to students who are not in this course.

