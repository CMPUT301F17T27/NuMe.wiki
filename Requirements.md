# Use Cases
1. AddHabit<br>
   Actor:               User<br>
   Goal:                 User adds a new habit with a title, reason, date to start, and schedule<br>
   Trigger:              User clicks the add habit button (on the side bar)<br>
   Pre-condition:        User knows the habit’s title, reason, date to start, and schedule<br>
   Post-condition:       The habit is stored <br>

   Basic flow:<br>
   1 - The user clicks the add habit button on their profile page<br>
   2 - The user fills out the habit title, reason, date to start, and schedule fields<br>
   3 - The user clicks save, and the the habit is stored<br>

   Exception:<br>
   2.1 User enters title longer than 20 chars<br>
   2.1.1 Prompt for smaller title<br>
   2.2 User enters reason longer than 30 chars<br>
   2.2.1 Prompt for smaller reason<br>
   3. Network Connection is lost<br>
   3.1 Habit is stored locally<br>
   3.2 When the connection is restored the habit is synced<br> 



2. EditHabit<br>
   Actor:                User<br>
   Goal:                 The user edits the title, reason, date to start, and/or schedule of the habit<br>
   Trigger:              The user clicks the edit button in ViewHabit<br>
   Pre-condition:        The habit exists<br>
   Post-condition:       The data of the habit will be updated<br>

   Basic flow:<br>
   1 - While viewing a habit, the user clicks the edit button<br>
   2 - User edits the title, reason, date to start, and schedule of the habit<br>
   3 - Saves changes to habit, and returns to ViewHabit of that particular habit<br>

   Exception:<br>
   2.1 User enters a title longer than 20 chars<br>
   2.1.1 Prompt for smaller title<br>
   2.2 User enters a reason longer than 30 chars<br>
   2.2.1 Prompt for smaller reason<br>
   3. Network Connection is lost<br>
   3.1 Habit is stored locally<br>
   3.2 When the connection is restored, the habit is synced <br> 



3. DeleteHabit<br>
   Actor:                User<br>
   Goal:                 The user deletes the habit<br>
   Trigger:              The user clicks the delete button while in ViewHabit<br>
   Pre-condition:        The habit exists<br>
   Post-condition:       The habit gets deleted<br>

    Basic flow:<br>
    1 - User open a habit<br>
    2 - User clicks delete<br>
    3 - The habit is deleted and the user is returned to their profile/habits list page<br>

   Exception:<br>
   3. Network Connection is lost<br>
   3.1 Habit deletion is stored locally<br>
   3.2 When the connection is restored, the habit record is removed<br> 



4. ViewHabit<br>
   Actor:                User<br>
   Goal:                 View the information of a single habit and give buttons to edit and delete the habit<br>
   Trigger:              User selects a habit <br>
   Pre-condition:        The habit exists<br>
   Post-condition:       The details of a habit are displayed<br>

    Basic flow:<br>
    1 - User opens a habit<br>
    2 - The details of the habit are displayed<br>



5. AddEvent<br>
   Actor: User<br>
   Goal: Adds an event<br>
   Trigger: User clicks the add button in the ViewHabit page<br>
   Pre-condition: There is an existing habit <br>
   Post-condition: On completion, creates an event <br>

   Basic Flow: <br>
   1 - User Opens a Habit<br>
   2 - User clicks AddEvent<br>
   3 - User is brought to a new page where they can add a photo, location, and comment to their event<br>
   4 - User saves the event and is brought back to the ViewHabit page<br>

   Exceptions: 
   3.1 User Enters Comment longer than 20 chars<br>
   3.1.1 Prompt for smaller comment<br>
   3.2 User enters image larger than 65536 bytes<br>
   3.2.1 Prompt for smaller image<br>
   4. Network Connection is lost<br>
   4.1 Habit is stored locally<br>
   4.2 When the connection is restored, the habit is synced <br> 


6. EditEvent<br>
   Actor: User<br>
   Goal: Edit the selected event<br>
   Trigger: An event is selected from the ViewEventHistory page<br>
   Pre-condition: There is an existing event<br>
   Post-condition: The user edits the event<br>

   Basic Flow:<br>
   1 - User opens an event (which takes them to ViewEvent)<br>
   2 - User clicks the edit button<br>
   3 - User edits the photo, comment, and date completed fields<br>
   4 - User saves the changes and is brought back to ViewEvent<br>

   Exceptions: <br>
   3.1 User enters comment longer than 20 chars<br>
   3.1.1 Prompt for smaller comment<br>
   3.2 User enters image larger than 65536 bytes<br>
   3.2.1 Prompt for smaller image<br>
   4. Network connection is lost<br>
   4.1 Habit is stored locally<br>
   4.2 When the connection is restored habit is synced <br> 



7. DeleteEvent<br>
   Actor: User<br>
   Goal: Delete selected event<br>
   Trigger: User clicks delete in the ViewEvent page<br>
   Precondition: There is an existing event<br>
   Post-condition: The selected event is deleted<br>

   Basic Flow:<br>
   1 - User opens an event, which takes them to ViewEvent<br>
   2 - User clicks the delete button<br>
   3 - The event is deleted and the user is brought back to the ViewEventHistory page<br>

   Exception:<br>
   3. Network Connection is lost<br>
   3.1 Habit deletion is stored locally<br>
   3.2 When the connection is restored, the habit record is removed<br> 



8. ViewEvent<br>
   Actor: User<br>
   Goal: View an existing event<br>
   Trigger: User clicks an event from the ViewEventHistory page<br>
   Pre-condition: There's an existing event<br>
   Post-condition: The user has viewed the event<br>
   Qualities:<br>
   *ALL available details of the habit can be seen<br>

   Basic Flow:<br>
   1 - User clicks an event from the ViewEventHistory page<br>
   2 - The event info is displayed<br>



9. EditProfile<br>
   Actor: User<br>
   Goal: Edit your profile<br>
   Trigger: Selects edit profile on their profile page<br>
   Pre-condition: You have an existing account and are logged in<br>
   Post-condition: Saves updated profile info<br>
   Qualities:<br>
   *Be uniquely identifiable<br>

   Basic flow:<br>
   1 - User clicks the edit profile button<br>
   2 - User changes profile information<br>
   3 - System stores the changes in the database<br>

   Exception:<br>
   3. Network connection is lost<br>
   3.1 Profile changes are stored locally<br>
   3.2 When the connection is restored, the profile changes are synced<br> 



10. ViewHabitEvents<br>
   Actor: User<br>
   Goal: Get a rundown of your past habit events<br>
   Trigger: User clicks view habit events button from the profile page<br>
   Pre-condition: None (can view with no habits)<br>
   Post-condition: Display past habit events in reverse chronological order<br>
    Qualities:<br>
    *Sorted newest first<br>
    *Option to sort by habit type<br>
    *Search for habits whose comment contains a given word<br>

    Basic flow:<br>
    1 - User clicks the view habit events button on the profile page<br>
    2 - User has the option to filter based on criteria<br> 
    3 - System shows a list of filtered habit events<br>



11. ViewFollowingHabits<br>
    Actor: User<br>
    Goal: See the habits and events of all the people you are following<br>
    Trigger: User clicks on the view following button on their profile page<br>
    Pre-condition: None (they can go to this page when they aren't following anyone)<br>
    Post-condition: They have seen the habits and events of whom they are following<br>
    Qualities:<br>
    *View the habits of who you're following, not just who you've requested to follow<br>

    Basic flow:<br>
    1 - User clicks on the view following button<br>
    2 - System shows a list of habits from people that the user is following<br>



12. FollowUser<br>
    Actor: User<br>
    Goal: Send a follow request to a given user<br>
    Trigger: The user clicks the follow button beside a name on the SearchProfiles page<br>
    Pre-condition: The search list from SearchProfiles isn't empty<br>
    Post-condition: The request appears in the target user's notifications<br>
    Qualities:<br>
    *Not allow requests after 1 has been declined. To prevent spam<br>

    Basic flow:<br>
    1 - User searches for a profile using SearchProfiles<br>
    2 - User clicks follow beside a name in the list<br>
    3 - System sends the request to the user that will appear in their notifications<br>
 


13. Notifications<br>
    Actor: User<br>
    Goal: View the list of follow requests and people who are beating you at a particular habit type<br>
    Trigger: User clicks the notifications button on their profile page<br>
    Pre-condition: None (The user can view this page with no notifications)<br>
    Post-condition: The user has viewed their notifications<br>
    Qualities:
    *All notifications send a push notification

    Basic flow:<br>
    1 - The user clicks on the notifications button on their profile page<br>
    2 - User either sees that someone is beating them or clicks the accept/reject button beside the list item<br>
    3 - System stores the action taken (if any) in the database<br>

    Exception:<br>
    3. Network Connection is lost<br>
    3.1 Follow decision is stored locally<br>
    3.2 When the connection is restored, the follow decision is synced<br> 



14. YourEventsMap<br>
    Actor: User<br>
    Goal: See the location of your habit events from your filtered list on ViewHabitEvents
    Trigger: The user either clicks the map button in the ViewHabitEvents page<br>
    Pre-condition: None (you can still view the map with no habits)<br>
    Post-condition: You have viewed the location of your habit events<br>
    Qualities:<br>
    
    Basic flow:<br>
    1 - User clicks the map button in the ViewHabitEvents page<br>
    2 - User optionally toggles the highlight within 5km button<br>
    3 - If button is toggled on, only the habit events within 5km are displayed<br>
    4 - If button is toggled off, all the habits from the filtered ViewHabitEvents list are shown<br>
    
    Exception:<br>
    1. Network Connection is lost<br>
    1.1 Return to the ViewHabitEvents page<br>



15. ViewStats<br>
    Actor: User<br>
    Goal: To see a habit's statistics <br>
    Trigger: User clicks the stats button in the ViewHabit page<br>
    Pre-condition: Habit is exists<br>
    Post-condition: Stats are shown to the user<br> 

    Basic flow:<br>
    1 - User opens a habit<br>
    2 - User clicks the view stats button<br>
    3 - The stats are displayed for the selected habit<br> 



16. CreateAccount<br>
    Actor: User<br>
    Goal: The user creates an account<br>
    Trigger: User clicks the create account button on the login page<br>
    Pre-condition: None<br>
    Post-condition: Account is created<br>

    Basic flow:<br>
    1 - User clicks the create account button on the login page<br>
    2 - User enters a username, password, and their full name<br>
    3 - User clicks save<br>
    4 - The account is saved to the database and the user goes back to the login page<br> 

    Exception:<br>
    2.1 User Enters empty fields <br>
    2.1.1 Prompt for mandatory fields<br>
    2.2 User enters a taken username<br>
    2.2.1 Prompt for a different username<br>
    4. Network connection is lost<br>
    4.1 Prompt that the connection must be restored before an account is created



17. FollowingEventsMap<br>
    Actor: User<br>
    Goal: See the location of habit events from people you're following<br>
    Trigger: User clicks the map button on the ViewFollowingHabits page<br>
    Pre-condition: None (You can click the map button when, you're not following anyone)<br>
    Post-condition: You see the locations of the habit events from people you're following.<br>
    Qualities:<br>
    *Highlight habit events for my followers who are within 5km<br>

    Basic flow:<br>
    1 - User clicks the map button on the ViewFollowingHabits page<br>
    2 - The map is displayed<br>
    3 - The user can optionally toggle the highlight within 5km button<br>
    4 - If toggled on, only habit events within 5km of them are shown<br>
    5 - If toggled off, all habit events of people they're following are shown<br>

    Exception:<br>
    2. Network Connection is lost<br>
    2.1 Return to the ViewFollowingHabits page<br>



17. UserLogin<br>
    Actor: User<br>
    Goal: User logs in to their profile<br>
    Trigger: User enters their login info and clicks the login button on the login page<br>
    Pre-condition: The user has an account<br>
    Post-condition: The user is logged in and is brought to their profile<br>
    Qualities:<br>
 
    Basic flow:<br>
    1 - User enters their info<br>
    2 - User clicks login<br>
    3 - User is brought to their profile page if the info is correct

    Exception:<br>
    2.1 User submits incorrect info<br>
    2.1.1 Prompts user to re-enter info<br>
    2.2 Network connection is lost<br>
    2.2.1 Prompt the user to try again when they have re-connected<br>