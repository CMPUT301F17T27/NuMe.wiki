# Use Cases
1. AddHabit<br>
   participating actor:  user/participant<br>
   goal:                 user add new habit with brief title, reason, date to start, schedules<br>
   trigger:              user click the add habit button (on the side bar)<br>
   precondition:         user knows the habit’s title, reason, date to start and schedules (to practice the habit)<br>
   postcondition:        on success, user’s input will be stored <br>

   Basic flow:<br> 
   1 - User creates a new habit with title, reason, date to start, schedule.<br>
   2 - System stores the habit.<br>

   Exception:<br>
   1.1 User Enters Title longer than 20 chars<br>
   1.1.1 Prompt for smaller title<br>
   1.2 User Enters reason longer than 30 chars<br>
   1.2.1 Prompts for smaller reason<br>
   2. Network Connection is lost<br>
   2.1 Habit is Stored locally<br>
   2.2 When connection is restored Habit is synced <br> 



2. EditHabit<br>
   participating actor:  user/participant <br>
   goal:                 user want to edit the title, reason, date to start, and schedules<br>
   trigger:              user click the edit button to enable the editText file<br>
   precondition:         user knows what habit to edit and what want to edit<br>
   postcondition:        after on success, the data of the habit will be updated<br>

   Basic flow:<br>
   1 - User selects a habit.<br>
   2 - User edits title, reason, date and schedules of the habit.<br>
   3 - Commits changes to Habit.<br>

   Exception:<br>
   2.1 User Enters Title longer than 20 chars<br>
   2.1.1 Prompt for smaller title<br>
   2.2 User Enters reason longer than 30 chars<br>
   2.2.1 Prompts for smaller reason<br>
   3. Network Connection is lost<br>
   3.1 Habit is Stored locally<br>
   3.2 When connection is restored Habit is synced <br> 


3. DeleteHabit<br>
   participating actor:  user/participant <br>
   goal:                 user want to delete the record of habit<br>
   trigger:              user click the delete button (after entering the ViewHabit mode)<br>
   precondition:         user knows what habit want to delete<br>
   postcondition:        after successfully delete, the record of the habit will be removed<br>

    Basic flow:<br>
    1 - User open a habit.<br>
    2 - User deletes the habit.<br>
    3 - The Habit record is deleted.<br>

   Exception:<br>
   3. Network Connection is lost<br>
   3.1 Habit deletion is stored locally<br>
   3.2 When connection is restored, Habit record is removed<br> 

4. ViewHabit<br>
   participating actor:  user/participant <br>
   goal:                 user want to view what habit need to be done today, and the habit with detailed 
                         information<br>
   trigger:              User selects a habit <br>
   precondition:         User has pre-existing habit <br>
   postcondition:        Displays detailed information about the habit.<br>

    Basic flow:<br>
    1 - User open a habit.<br>
    2 - Displays detailed information about the habit.<br>


5. AddEvent<br>
   Actors: User<br>
   Goal: Adds an Event<br>
   Trigger: Completing a Planned Habit<br>
   Precondition: There is an existing Habit <br>
   Post-condition: On completion, creates an Event <br>

   Basic Flow: <br>
   1 - User Opens a Habit<br>
   2 - Habit is marked as complete<br>
   3 - User has option to add comments and photo and location<br>
   4 - Save Habit<br>

   Exceptions: 
   3.1 User Enters Comment longer than 20 chars<br>
   3.1.1 Prompt for smaller comment<br>
   3.2 User Enters image larger than 65536 bytes<br>
   3.2.1 Prompts for smaller image<br>
   4. Network Connection is lost<br>
   4.1 Habit is Stored locally<br>
   4.2 When connection is restored Habit is synced <br> 


6. EditEvent<br>
   Actors: User<br>
   Goal: Editing selected Event<br>
   Trigger: Opening an Event<br>
   Precondition: There is an existing Event<br>
   Post-condition: Commits changes to Event<br>

   Basic Flow:<br>
   1 - User Opens an Event<br>
   2 - System displays Event info<br>
   3 - User may edit the Event Fields<br>
   4 - User Saves Changes to Event<br>

   Exceptions: <br>
   3.1 User Enters Comment longer than 20 chars<br>
   3.1.1 Prompt for smaller comment<br>
   3.2 User Enters image larger than 65536 bytes<br>
   3.2.1 Prompts for smaller image<br>
   4. Network Connection is lost<br>
   4.1 Habit is Stored locally<br>
   4.2 When connection is restored Habit is synced <br> 


7. DeleteEvent<br>
   Actors: User<br>
   Goal: Deletes selected Event<br>
   Trigger: Opens Event<br>
   Precondition: There is an existing Event<br>
   Post-condition: The selected Event is deleted<br>

   Basic Flow:<br>
   1 - User Opens an Event<br>
   2 - User Selects Deletion Option<br>
   3 - Record is Deleted<br>

   Exception:<br>
   3. Network Connection is lost<br>
   3.1 Habit deletion is stored locally<br>
   3.2 When connection is restored, Habit record is removed<br> 

8. ViewEvent<br>
   Actors: User<br>
   Goal: View an existing event<br>
   Trigger: Opens Habit<br>
   Precondition: There's an existing event.<br>
   Post-condition: The user has viewed the event<br>
   Qualities:<br>
   *ALL available details of the habit can be seen<br>

   Basic Flow:<br>
   1 - User Opens an Event<br>
   2 - System displays Event info<br>

9. EditProfile<br>
   Actors: User<br>
   Goal: Edit your profile<br>
   Trigger: Selects profile settings<br>
   Precondition: You have an existing account and logged in<br>
   Post-condition: Commits updated Profile info<br>
   Qualities:<br>
   *Be uniquely identifiable<br>

   Basic flow:<br>
   1 - User opens profile settings.<br>
   2 - User changes profile information.<br>
   3 - System stores changes in the database.<br>

   Exception:<br>
   3. Network Connection is lost<br>
   3.1 Habit deletion is stored locally<br>
   3.2 When connection is restored, Habit record is removed<br> 

10. ViewHabitHistory<br>
   Actors: User<br>
   Goal: Get a rundown of your past habits<br>
   Trigger: Opens profile<br>
   Precondition:(none, can view with no habits)<br>
   PostCondition: Display past Habits in reverse Chronological order<br>
    Qualities:<br>
    *Sorted newest first<br>
    *Option to sort by habit type<br>
    *Search for habits whose comment contains a given word<br>

    Basic flow:<br>
    1 - User opens profile.<br>
    2 - User has option to filter based on criteria<br> 
    3 - System shows a list of habits.<br>


11. ViewFollowingHabits (Edited from ViewFollowersHabits for more clarity)<br>
    Actor: User<br>
    Goal: See the habits and events of all the people you are following<br>
    Trigger: On their main page/feed (~expand~)<br>
    Precondition: User is following someone and that person has accepted<br>
    Post-condition: They have seen the habits and events of who they are following<br>
    Qualities:<br>
    *View the habits of who you're following, not just who you've requested to follow<br>

    Basic flow:<br>
    1 - User opens the main page.<br>
    2 - System shows a list of habits of people user is following.<br>


12. FollowUser<br>
    Actor: User<br>
    Goal: Send a follow request to a given user<br>
    Trigger: On the user's profile (~expand~)<br>
    Precondition: They are on the profile page of who they want to follow<br>
    Post-condition: They request appears somewhere for the target user<br>
    Qualities:<br>
    *Not allow requests after 1 has been declined. To prevent spam<br>

    Basic flow:<br>
    1 - User goes to other user's profile.<br>
    2 - User sends the following request.<br>
    3 - System sends the request to the user.<br>
 
13. AcceptFollower<br>
    Actor: User<br>
    Goal: Accept/Reject a follow request<br>
    Trigger: In the user's notification of the request<br>
    Precondition: There was a request in  the first place<br>
    Post-condition: The request has either been accepted or rejected<br> 

    Basic flow:<br>
    1 - System shows a notification of follow request to the user.<br>
    2 - User opens the notification.<br>
    3 - User accepts or rejects the request.<br>
    4 - System stores the data in the database.<br>

    Exception:<br>
    4. Network Connection is lost<br>
    4.1 Follower decision is stored locally<br>
    4.2 When connection is restored, Follower decision is commited<br> 

14. YourHabitsMap (Uses same map as )<br>
    Actor: User<br>
    Goal: See the location of your habits<br>
    Trigger: User selects Show Habit Locations<br>
    Precondition: (none, you can still view the map with no habits)<br>
    Post-condition: You have viewed the location of the habits.<br>
    Qualities:<br>

    Basic flow:<br>
    1 - User opens profile.<br>
    2 - Systems shows the profile.<br>
    3 - User opens the map of habits.<br>
    4 - User Selects View Own Habits <br>
    5 - System shows the map with locations of habits based on Habit History.<br>
    6 - User has optional to highlight habits within 5km<br>
    
    Exception:<br>
    3. Network Connection is lost<br>
    3.1 Return to step 1<br>

15. ViewStats<br>
    Actor: User<br>
    Goal: To see Habit Statistics <br>
    Trigger: User Opens Stats on specific habit<br>
    Precondition: Habit is pre-existing<br>
    Post-condition: Stats are shown to User<br> 

    Basic flow:<br>
    1 - User opens a habit.<br>
    2 - User opens veiwStats.<br>
    3 - displays stats for selected Habit<br> 

16. CreateAccount<br>
    Actor: User<br>
    Goal: Creates an Account<br>
    Trigger: User selects Create Account<br>
    Precondition: <br>
    Post-condition: Account is created<br>

    Basic flow:<br>
    1 - User selects CreateAccount<br>
    2 - User enters Username, Password and Real name<br>
    3 - User selects save<br>
    4 - Account is Created<br> 

    Exception:<br>
    2.1 User Enters empty fields <br>
    2.1.1 Prompts for mandatory fields<br>
    2.2 User Enters taken Username<br>
    2.2.1 Prompts for smaller reason<br>
    4. Network Connection is lost<br>
    4.1 Account info is stored locally<br>
    4.2 When connection is restored, Account info is commited<br> 

17. FollowingHabitsMap<br>
    Actor: User<br>
    Goal: See the location of habits from people you're following<br>
    Trigger: User selects Show Habit Locations<br>
    Precondition: You are following Users<br>
    Post-condition: You have the locations of the habits from people you're following.<br>
    Qualities:<br>
    *Highlight habit events for my followers who are within 5km<br>

    Basic flow:<br>
    1 - User opens profile.<br>
    2 - Systems shows the profile.<br>
    3 - User opens the map of habits.<br>
    4 - User Selects Following Habits <br>
    5 - System shows the map with locations of people your following habits.<br>
    6 - User has optional to highlight habits within 5km<br>

    Exception:<br>
    3. Network Connection is lost<br>
    3.1 Return to step 1<br>


17. UserLogin<br>
    Actor: User<br>
    Goal: User Logins into their Profile<br>
    Trigger: User selects login<br>
    Precondition: You have an account<br>
    Post-condition: You are login into your profile.<br>
    Qualities:<br>
 
    Basic flow:<br>
    1 - User selects Login<br>
    2 - User enters account info<br>
    3 - User submits info<br>
    4 - User is logged in <br>

    Exception:<br>
    3 User submits incorrect info<br>
    3.1 Prompts user to re-enter info<br>
    Exception:<br>
    4. Network Connection is lost<br>
    3.1 Prompts User to try again at later time<br>