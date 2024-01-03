Semesters, Courses, and Groups are the three main structures for organizing groups of students.  All three can be used concurrently, and each have slightly different uses, as explained below.  Badges can also be used to group students but badges are not covered in this article.

When a student joins a course, they must select a [Semester](#Semesters), [Group](#Group), and [Course](#Courses).

***

# Semesters

A Semester is used to group students in time; it has a start date and an end date.  Unlike Courses and Groups, a semester is only used once, and there can never be more than one active semester at a time. When a semester if over, it should be closed, and a new semester should be created for a new period of time.  This indicates the end of a course (or group of courses) or school year, or training period, etc.. If you are using the optional [[Mark Calculations]] feature, then accurate semester dates are needed to calculate a student's current percentage mark.
   > ![image](https://github.com/bytedeck/bytedeck/assets/10604391/b6e467c3-2be8-4d23-a755-a5b30c7c22c1)


Note that whether your courses are over at the end of a school year, semester, term, quarter, or whatever other training/education period your courses use, in ByteDeck all of these will use the same "Semester" mechanic.

### The Default Semester

New decks come pre-loaded with a single Semester, which is active by default.  The first time you use your deck you can pretty much ignore the semester mechanic (unless you want to use the optional [[Mark Calculations]]).  You may not even notice it exists!

   > ![image](https://github.com/bytedeck/bytedeck/assets/10604391/02f6a70f-1254-4850-8b4a-3e7350503535)

However, when your course is finished, you'll want to close the semester and start a new one before you accept new students.  Only students registered in a course in the currently active semester count toward the maximum number of users that comes with your [subscription](https://bytedeck.com/pages/subscribe/).

If you run your course using a continuous registration, where users can start at any time, as opposed to fixed start and end dates, then you will need to deactivate older students who are no longer using the system to prevent going over your subscription limit (do this by unticking the "Active" option when editing a user's profile; note that deactivated users cannot log in to your deck).

### Creating a new Semester

If there is a logical end point for the course(s) you run on your deck, then you should start the next group of students in a new Semester.  The first step is to create the new Semester. We recommend doing this before you close the old semester.

1. Create a new Semester in from _Admin > Semesters_ by hitting the "New" button:
   > ![image](https://github.com/bytedeck/bytedeck/assets/10604391/ce1433b5-84b4-42ad-ab40-236d9ae17cc9)
2. Provide start and end dates for the semester (these can be changed later), ignore Excluded Dates for now (these are only relevant if you are using the optional [Mark Calculations]], then hit Create.
3. You should now see the new Semester you just created in the list, but the old one will still be active and highlighted:
   > ![image](https://github.com/bytedeck/bytedeck/assets/10604391/db2a997d-a4b3-4b7e-bea2-ae4ce4c0849a)

You can have as many Semesters as you like, but only one Semester can be active at any time. This is the semester that will be used when students join a course.

The next step is to close the old but still active Semester.

### Closing the Active Semester

You should only close the active semester when a course is completed and the students will no longer need to complete quests for the course.  This might be at the end of a school year, training session, or between semesters/terms/quarters depending on your course length.

When the active Semester is closed:
* all announcements are archived (they are moved to the Announcements page's Archive tab and are no longer visible to students)
* any in-progress (including returned) submissions are deleted.
* all students currently registered in a course will have their final XP recorded for the course.  This number will appear on their profile under their list of courses.
   > ![image](https://github.com/bytedeck/bytedeck/assets/10604391/4cd81f43-99e1-4a40-960e-993ad2b0254b)
* all students will have their XP reset to 0.
* all students are removed from the "Current Semester" user list.  However the students are still active and they can be view from the "All Active" button:
   > ![image](https://github.com/bytedeck/bytedeck/assets/10604391/ab819e49-3064-4d8c-b3fe-aacbc7b85d6c)
* all completed quests for that student will move to the "Past Quests" list on their profile:
   > ![image](https://github.com/bytedeck/bytedeck/assets/10604391/d02e2cfd-8156-49c4-b1fd-184d6c7be1a6)
* students will no longer see any Available Quests tab when they log in (except for special quests with the advanced setting "Available outside course" turned on).  They will need to join a new course before they can do more quests.

Warning: Once closed, a semester cannot be reopened!

(Here's an example of my [actual semester list](https://github.com/bytedeck/bytedeck/assets/10604391/865e1397-1e55-41f0-b817-19a7a6f6814f), since I created Bytedeck in 2015.  You can see the two 5-month semesters per year, Sep to Jan and Feb to Jun, except for 2020-2022 during the pandemic where things got weird :)

When you are ready to close the active Semester:
1. Click the "Close" button (Note that the site won't let you close an active semester if there are quests awaiting approval, you will need to either return or approve all quests on the Quest Approvals page; if you don't see any quests there, make sure to check all groups by hitting the "All" button at the top of the Quest Approvals page)
   > ![image](https://github.com/bytedeck/bytedeck/assets/10604391/c57df446-9b58-40fc-917d-a732f40cdcf3)
2. The buttons will dissappear from the semester, but you will notice it is still active (green).  The is a bad state to leave your deck in!
   > ![image](https://github.com/bytedeck/bytedeck/assets/10604391/98236197-de40-40ec-9c13-c300c01a15ce)
3. Now active the new semester by hitting the green "Activate" button:
   > ![image](https://github.com/bytedeck/bytedeck/assets/10604391/9b405d65-88a1-4ed2-9e91-17bcab71b048)
4. The new semester will now be active, and any student that joins a course will be added to the new semester.
   > ![image](https://github.com/bytedeck/bytedeck/assets/10604391/07c20679-1654-417b-835b-afe87cd27361)

Note that only students that have joined a course in the active semester count towards your subscription's user limit.



***


# Groups

_Admin > Groups

Groups are used to group cohorts of students together under a teacher. If you only use your deck to teach a single group of students, then you can probably ignore the Groups feature.

New decks come pre-loaded with a single Group.
> ![image](https://github.com/bytedeck/bytedeck/assets/10604391/e10c0ee5-a925-459e-a9d7-11fcc01f7fb8)

Each group is assigned a teacher, which allows for multiple teachers to teach together, using the same deck. The owner of the deck is automatically assigned as the Default group's teacher, when your deck is created.

In a high school context, you might create a group for each period that you teach, for example, "A" Block and "B" Block, etc.  There are more creative and collaborative was to use blocks, however.  For example, different teachers at different school could teach using a shared deck.

The label for "Group" can be changed to fit your educational context. For example, I use "Block" in my deck because I teach in a high school with four different time blocks. Set this in _Admin > Site Configuration_:
> ![image](https://github.com/bytedeck/bytedeck/assets/10604391/8d5491d7-463c-4fb1-849a-a85046700098)

A teacher will only see student submissions in their Quest Approvals tab from students that have a course in a group where they are the assigned teacher. This is indicated by the "My Blocks" button at the top of the Quest Approval page. To see submissions from all Blocks, click the "All" button.
   > ![image](https://github.com/bytedeck/bytedeck/assets/10604391/d743bcf0-cc2b-4689-8070-4b7a4b907db3)


***

# Courses

_Admin > Courses_

A course is used to group students based on the content that should be available to them.  Courses can be used as a prerequisite for badges and quests.
