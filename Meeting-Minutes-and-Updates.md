### October 7th, 2021
* All work for Project part 2 should be on Github
* Our TA will be added to our Discord chat
* No executable code is expected to be provided for project part 2
* Just documentation (see deliverables)
* Add user interface mockups (pictures of what the activities look like) and storyboard sequences (pictures of the activities and their associated relationships...eg. this activity goes to this activity when you click on a button) to the wiki part of Github
* Drawing applications can be used to create the pictures
* Add user stories to the Projects part of Github
* Splitting up tasks 
  * Product Backlog (which contains user stories): Elena and Emma (be done by Saturday, October 9th 11:59 PM)
  * User interface mockups and storyboard sequences: Tokon and Samuel (be done by October 11th 11:59 PM)
  * CRC cards: Diana and Derek (be done by October 13th 11:59 PM)
* If possible, maybe we can have meetings every 2 days at a specific time so that we can see how everyone is going, and if they have any issues
Maybe not make it mandatory since everyone’s busy?
  * Or maybe we can just constantly communicate on Discord and ask each other questions?
   * Thoughts??

* Weekly meetings with TA in lab
* Will ask one by one:
  * After meeting last week, what have you completed? Any obstacles?
  * What do you plan to do next?

* User Interface Mockups and Storyboard Sequences
  * For Project Part 2, these would be for the entire app, and will be updated as we go along

---
*Clarification:* Difference between habits and habit events
  * It can be thought of this way: A user can post a habit, and a habit contains some properties such as a comment. These properties can be regarded as habit events. They might have similar requirements (eg. deleting a habit vs deleting a habit event). In terms of the delete example, a user can delete habits directly, but he/she also can only delete comments he/she writes in this comment. 
*  **SEE MORE CLARIFICATIONS UNDER NOVEMBER 4th**
---

### October 14th, 2021
* 2 activities per person (we all start at the same time...no specific deadlines for each of us)
* Can ask each other for help if needed
* Remember to constantly communicate with group members who might be working on related activities
* Find a time to meet with the TA outside of lab time
  * Possible time: Thursday at 3pm → see if this works for the TA (let him know through email or Discord)
  * Other possible time: Tuesday after 5pm

### October 16th, 2021 - Splitting of activities
1. Login, Sign up, New User - Tokon
2. Create, No. of days, Start date - Diana
3. All habits, Edit/Delete, Comments - Elena
4. Today’s list, Empty comment, Map - Emma
5. Profile, Request, Camera - Samuel
6. Other user, Friends, Another user - Derek

*Some responsibilities may have been changed.*

### October 27th, 2021 
* The project description has been updated yesterday, so any new user stories or updated user stories have been added or updated on Github
* Goals for halfway checkpoints: login, sign up, create, all habits, edit/delete, profile, and today's list + issues with the label **Halfway Checkpoint**

### November 2nd, 2021
* All have access to the Firebase called ProjectHabits
* Maybe make use of UID somehow and connect it to habits?
* Possible Firebase idea → Collection where users are documents → Each user document contains a collection of their habits

### November 4th, 2021 - Some Clarifications
* As a doer, I want to denote a habit event when I have done a habit as planned [US 02.01.01 - Habit Event #4]
  * Basically, this story means even though a habit is done, users still can
modify the habit event.
  * What does the word DONE mean? → That's up to us...when is a habit considered to be done? When it's done by the end of the day? When the user has done their habit for all the days listed (eg. if they say they will do this habit on Mondays, Wednesdays, Friday)? What happens if a user "lies" about completing a day, even though they didn't, etc?
  * When the user is done with a habit, they can add some habit events to it, such as an *optional* comment, *optional* photograph, *optional* location for this habit
