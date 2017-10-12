# Use Cases
1. AddHabit<br>
   participating actor:  user/participant<br>
   goal:                 user add new habit with brief title, reason, date to start, schedules<br>
   trigger:              user click the add habit button (on the side bar)<br>
   precondition:         user knows the habit’s title, reason, date to start and schedules (to practice the habit)<br>
   postcondition:        on success, user’s input will be stored in elasticsearch database<br>



2. EditHabit<br>
   participating actor:  user/participant <br>
   goal:                 user want to edit the title, reason, date to start, and schedules<br>
   trigger:              user click the edit button to enable the editText file<br>
   precondition:         user knows what habit to edit and what want to edit<br>
   postcondition:        after on success, the data of the habit on elasticsearch will be updated<br>


3. DeleteHabit<br>
   participating actor:  user/participant <br>
   goal:                 user want to delete the record of habit<br>
   trigger:              user click the delete button (after entering the ViewHabit mode)<br>
   precondition:         user knows what habit want to delete<br>
   postcondition:        after successfully delete, the record of the habit will be removed in elasticsearch<br>



4. ViewHabit<br>
   participating actor:  user/participant <br>
   goal:                 user want to view what habit need to be done today, and the habit with detailed 
                         information<br>
   trigger:              landing page; user click the single habit (on list)<br>
   precondition:         user will see the today’s habit as landing page <br>
   postcondition:        the activity change to detailed mode with correct selection <br>


5. AddEvent
<br>Actors: User
<br>Goal: Adds an Event
<br>Trigger: Completing a Planned Habit
<br>Precondition: There is an existing Habit 
<br>Post-condition: On completion, creates an Event 
<br>Basic Flow: 
<br>* User Opens a Habit
<br>* Habit is marked as complete
<br>* User has option to add comments and photo
<br>* Save Habit
<br>Exceptions: 
<br>* Comment is too long, Truncate comment
<br>* Picture is too large, error when uploading 
<br>Qualities: 
<br>* Comment no longer than 20 characters
<br>* Photo can not exceed 65536 bytes
<br>

6. EditEvent
<br>Actors: User
<br>Goal: Editing selected Event
<br>Trigger: Opening an Event
<br>Precondition: There is an existing Event
<br>Post-condition: Commits changes to Event
<br>Basic Flow:
<br>* User Opens an Event
<br>* System displays Event info
<br>* User may edit the Event Fields
<br>* User Saves Changes to Event
<br>Exceptions:
<br>* Comment is too long, Truncate comment
<br>* Picture is too large, error when uploading 
<br>Qualities: 
<br>* Comment no longer than 20 characters
<br>* Photo can not exceed 65536 bytes
<br>

7. DeleteEvent
<br>Actors: User
<br>Goal: Deletes selected Event
<br>Trigger: Opens Event
<br>Precondition: There is an existing Event
<br>Post-condition: The selected Event is deleted
<br>Basic Flow:
<br>* User Opens an Event
<br>* User Selects Deletion Option
<br>* Record is Deleted
<br>Exceptions:
<br>*
<br>Qualities: 
<br>*

8. ViewEvent
9. AddProfile
10. ViewHabitHistory
11. ViewFollowersHabits
12. FollowUser
13. AcceptFollowee
14. ViewMap