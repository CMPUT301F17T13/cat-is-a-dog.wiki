
1.
    - **User Story Ref** US 01.01.01, US 01.06.01
    - **Name** CreateHabit 
    - **Goal** User wants to begin tracking a habit
    - **Trigger** User is in the "My Habits" interface presses the floating plus button
    - **Precondition** 
    - **Postcondition** Habit is added to the user's list of tracked habits
    - **Exceptions**
        1. If either the title or habit schedule is empty and the user presses Ready to Go, no action occurs.
        2. If the user exits the Add Habit interface without saving, no habit is created
    - **Basic Flow** 
        1. Add Habit interface opens on app
        2. User enters a title for the habit, no more than 20 characters
        3. User enters a reason, no more than 30 characters long.
        4. App prompts the user to enter which days of the week the habit should occur on (MTWTFSS buttons). User selects at least one day of the week.
        5. User enters a start date for the habit, which is defaults to "now". User either changes the start date using a calendar picker or clicks "Ready to Start!"
        6. A new habit is assigned to the user and they are brought back to their habit summary page
2.
    - **User Story Ref** US 01.03.01 US 01.08.01
    - **Name** ViewHabit
    - **Goal** User sees a detailed view of all habit information
    - **Trigger** User is in the "My Habits" tab and long presses on a habit item
    - **Precondition** User has at least one habit
    - **Postcondition** User can see all of one habit's details
    - **Exceptions** 
    - **Basic Flow** 
        1. User enters "Habit Details" interface, he/she can view the habit title, reason, start date and
completion metrics over time for that habit
        2. Pressing the "Edit" button brings the user to the "Edit Habit" interface
        3. Pressing the "Delete" button deletes the user interface
        4. User uses the return button to go back to the "Habit Summary" interface
3.
    - **User Story Ref** US 01.04.01, US 01.06.01
    - **Name** EditHabit
    - **Goal** User changes the habit details
    - **Trigger** User is in the "Habit Details" interface and presses an "Edit Details" button
    - **Precondition** The habit exists
    - **Postcondition** 
    - **Exceptions** 
        1. If user closes the app or exits without saving, they will be brought back to the "Habit Details" interface with the habit unchanged
    - **Basic Flow** 
        1. User enters "Edit Habit" interface. The title, reason, start date and schedule are editable to the user
        2. User presses the "Save Changes" button and is returned to the "Habit Details" interface for that habit
4.
    - **User Story Ref** US 01.05.01
    - **Name** DeleteHabit
    - **Goal** User deletes the habit from his list
    - **Trigger** User is in the "Habit Details" interface and presses an "Delete" button
    - **Precondition** The habit exists
    - **Postcondition** The habit is permanently deleted from their list
    - **Exceptions** 
        1. Upon deletion, user is brought back to the "Habit Summary" interface
    - **Basic Flow** 
5.
    - **User Story Ref** US 01.03.01, US 01.04.01, US 01.05.01, US 01.08.01
    - **Name** GetMyHabits
    - **Goal** User sees a summary of all their habits
    - **Trigger** User selects "Habit Summary" from the navigation menu, then goes to the "My Habits" tab (default)
    - **Precondition** 
    - **Postcondition** User sees a summary of all their habits, with Title, Weekly Schedule and Visual Status indicated
    - **Exceptions** 
        1. If user has no habits to display, a friendly message is shown instead urging the user to add their first habit
    - **Basic Flow** 
        1. User enters "Habit Summary" interface, which has a default tab of "My Habits"
        2. User can browse through all their habits, with the title, schedule and visual status displayed
        3. Long pressing on a habit navigates to the "View Habit" interface
6.
    - **User Story Ref** US 01.07.01
    - **Name** GetTodoHabits
    - **Goal** User sees the habits due today
    - **Trigger** User selects "Habit Summary" from the navigation menu and then the "Todo" tab
    - **Precondition** User has at least one habit
    - **Postcondition** User sees a summary of all their habits due today, with Title, Visual Status and "Add Habit Event" button 
    - **Exceptions** 
    - **Basic Flow** 
        1. User enters "Habit Summary" interface, "Todo" tab
        2. User can add an event for a habit due today by pressing the "Add Habit Event"
        3. User can navigate away from the interface using the navigation bar or the habit summary tabs provided
7.
    - **User Story Ref** US 05.03.01
    - **Name** GetFollowingHabits
    - **Goal** User sees a list of habits for participants they are granted to follow
    - **Trigger** User selects "Habit Summary" from the navigation menu and then the "Following" tab
    - **Precondition** User has at least one friend
    - **Postcondition** User sees a summary of all their friend's habits, with the title and visual status of each displayed
    - **Exceptions** 
    - **Basic Flow** 
        1. User enters "Habit Summary" interface, "Following" tab
        2. User can view their friend's habits and their respective statuses
        3. User can navigate away from the interface using the navigation bar or the habit summary tabs provided
8.
    - **User Story Ref** 
    - **Name** 
    - **Goal** 
    - **Trigger** 
    - **Precondition** 
    - **Postcondition** 
    - **Exceptions** 
    - **Basic Flow** 
9.
    - **User Story Ref** 
    - **Name** 
    - **Goal** 
    - **Trigger** 
    - **Precondition** 
    - **Postcondition** 
    - **Exceptions** 
    - **Basic Flow** 
10.
    - **User Story Ref** 
    - **Name** 
    - **Goal** 
    - **Trigger** 
    - **Precondition** 
    - **Postcondition** 
    - **Exceptions** 
    - **Basic Flow** 
11.
    - **User Story Ref** 
    - **Name** 
    - **Goal** 
    - **Trigger** 
    - **Precondition** 
    - **Postcondition** 
    - **Exceptions** 
    - **Basic Flow** 
12.
    - **User Story Ref** 
    - **Name** 
    - **Goal** 
    - **Trigger** 
    - **Precondition** 
    - **Postcondition** 
    - **Exceptions** 
    - **Basic Flow** 
13.
    - **User Story Ref** 
    - **Name** 
    - **Goal** 
    - **Trigger** 
    - **Precondition** 
    - **Postcondition** 
    - **Exceptions** 
    - **Basic Flow** 
14.
    - **User Story Ref** 
    - **Name** 
    - **Goal** 
    - **Trigger** 
    - **Precondition** 
    - **Postcondition** 
    - **Exceptions** 
    - **Basic Flow** 
15.
    - **User Story Ref** 
    - **Name** 
    - **Goal** 
    - **Trigger** 
    - **Precondition** 
    - **Postcondition** 
    - **Exceptions** 
    - **Basic Flow** 
16.
    - **User Story Ref** 
    - **Name** 
    - **Goal** 
    - **Trigger** 
    - **Precondition** 
    - **Postcondition** 
    - **Exceptions** 
    - **Basic Flow** 
17.
    - **User Story Ref** 
    - **Name** 
    - **Goal** 
    - **Trigger** 
    - **Precondition** 
    - **Postcondition** 
    - **Exceptions** 
    - **Basic Flow** 
18.
    - **User Story Ref** 
    - **Name** 
    - **Goal** 
    - **Trigger** 
    - **Precondition** 
    - **Postcondition** 
    - **Exceptions** 
    - **Basic Flow** 
19.
    - **User Story Ref** 
    - **Name** 
    - **Goal** 
    - **Trigger** 
    - **Precondition** 
    - **Postcondition** 
    - **Exceptions** 
    - **Basic Flow** 
20.
    - **User Story Ref** 
    - **Name** 
    - **Goal** 
    - **Trigger** 
    - **Precondition** 
    - **Postcondition** 
    - **Exceptions** 
    - **Basic Flow**  