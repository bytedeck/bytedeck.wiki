By default, your deck will only use XP, for you to interpret however you like.

However, with a little bit of setup your deck can convert that XP into a percentage. For example, maybe 500 becomes 50.0%.  The method used to calculate a percentage mark from XP won't be helpful for all use cases, so you'll have to decide for yourself.

If you would like to see options for other methods of converting XP to %, or have questions about the explanation below, please let us know in the [discussion forum](https://github.com/bytedeck/bytedeck/discussions) (you will need to be signed in with a free Github account to post).

## Turning on Mark Percentages

To enable this feature, tick the "Use mark percentages" options in your deck's configuration settings (Admin > Site Configuration):

![Use mark percentages option](/images/using-mark-calcs/use-mark-percentages.jpg)

Once turned on, percentages will now appear in several places.

* On the Students page a "Mark" column will now be available to display:
![Activating the Mark column on the Students page](/images/using-mark-calcs/students-marks.jpg)

* On each individual student's profile, a new button will appear to take them to their Mark Calculations page:
![Mark calculations page button on student profiles](/images/using-mark-calcs/profile-mark-calculations.jpg)

* Also, the XP displayed in a student's header bar will become a link to that student's Mark Calculations page
![Mark calculations page button on student profiles](/images/using-mark-calcs/xp-header-mark-calcs.jpg)

## Settings Used in the Conversion Calculations

In order to calculate percentages correctly, there are a few other things you need to make sure are properly set:

### Course XP for 100%

Each course in your deck has a setting "XP for 100%".   You can edit this from the Courses list (Admin > Courses), then hitting the edit button beside the course. 

This number should be the XP value a student needs to earn in order to achieve a mark of 100%.

![](images/using-mark-calcs/course-xp-for-100.jpg)

For example, the default is 1000, which means if a student has 686 XP at the end of the course, then they will have 68.6%.

If you changed "XP for 100%" to 800, then a student with 686 XP at the end of the course would have 686/800 = 0.8575 = 85.8% (all percentage calculations are rounded to one decimal point).

### Semester Length

The First Day and Last Day of your active semester (Admin > Semesters) need to be accurate if you are using the matk percentage feature.  This is because the XP to percentage conversion takes into account how far through the course the student is.  

Currently, the conversion currently assumes that students are expected to earn XP at a uniform rate throughout the course.  This assumption will not be accurate for many use cases, and may make this feature ineffective for you.

For example, a student is only one-quarter of the way through a semester, then their XP will be compared to 1/4 of the course's "XP for 100%" value when converting their XP to a percent.

A more specific example, assuming a course with "XP for 100%" set to 1000, and a Semester that is 100 days long: If the semester is only 1/4 of the way through (based on the First Day and Last Day of the Semester), then student percentage marks will be calculated from 250 XP (1000 XP x 1/4 = 250 XP).  So a student with 250 XP at this point would show a mark of 100%, and student with 125 XP would show a mark of 50%, and a student with 500% would show a mark of 200% (unless the "Cap marks at 100% option is ticked).

## Mark Calculations Page

Each student's Mark Calculations page (accessed by clicking their XP in the header bar, or the chart icon in their profile) contains a full breakdown of how their XP is converted to a percentage. 

The explanation given on this page is slightly different (it takes an extrapolation approach), but the result is the same.  You may find it easier to understand the XP to % conversion process by reading through a student's Mark Calculations page!

For instructors to access a student's Mark Calculations page, click the blue graph icon on the student's profile.

![Mark calculations page button on student profiles](/images/using-mark-calcs/profile-mark-calculations.jpg)