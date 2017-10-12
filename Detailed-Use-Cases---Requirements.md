
1.
    - **User Story Ref** US 01.01.01, US 01.06.01
    - **Name** CreateHabit 
    - **Goal** User wants to begin tracking a habit
    - **Trigger** User is in the "My Habits" interface presses the floating plus button
    - **Precondition** 
    - **Postcondition** Habit is added to the user's list of tracked habits
    - **Basic Flow** 
        1. Add Habit interface opens on app
        2. User enters a title for the habit, no more than 20 characters
        3. User enters a reason, no more than 30 characters long.
        4. App prompts the user to enter which days of the week the habit should occur on (MTWTFSS buttons). User selects at least one day of the week.
        5. User enters a start date for the habit, which is defaults to "now". User either changes the start date using a calendar picker or clicks "Ready to Start!"
        6. A new habit is assigned to the user and they are brought back to their habit summary page
    - **Exceptions**
        1. If either the title or habit schedule is empty and the user presses Ready to Go, no action occurs.
        2. If the user exits the Add Habit interface without saving, no habit is created
    - **Long Term** 
        1. Add Habit interface opens on app
        2. User enters a title for the habit, no more than 20 characters and presses "Next"
        3. App switches screens and prompts user to enter a reason, no more than 30 characters long. User enters reason and presses "Next"
        4. App switches screens and prompts the user to enter which days of the week the habit should occur on. User selects at least one day of the week and presses "Next"
        5. App switches screens and prompts the user for a start date, which is defaults to "now". User either changes the start date using a calendar picker or clicks "Ready to Start!"
        6. A new habit is assigned to the user and they are brought back to their TODO summary page

Use Case # | User Story Ref | Name | Goal | Trigger | Precondition | Postcondition | Basic Flow | Exceptions | Long Term
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
1 | US 01.01.01, US 01.06.01 | CreateHabit | User wants to begin tracking a habit | User is in the "My Habits" interface presses the floating plus button | | Habit is added to the user's list of tracked habits | 1. Add Habit interface opens on app<br> 2. User enters a title for the habit, no more than 20 characters<br> 3. User enters a reason, no more than 30 characters long.<br> 4. App prompts the user to enter which days of the week the habit should occur on (MTWTFSS buttons). User selects at least one day of the week.<br> 5. User enters a start date for the habit, which is defaults to "now". User either changes the start date using a calendar picker or clicks "Ready to Start!" <br> 6. A new habit is assigned to the user and they are brought back to their habit summary page | 1. If either the title or habit schedule is empty and the user presses Ready to Go, no action occurs.<br>2. If the user exits the Add Habit interface without saving, no habit is created | 1. Add Habit interface opens on app<br>2. User enters a title for the habit, no more than 20 characters and presses "Next"<br>3. App switches screens and prompts user to enter a reason, no more than 30 characters long. User enters reason and presses "Next"<br>4. App switches screens and prompts the user to enter which days of the week the habit should occur on. User selects at least one day of the week and presses "Next"<br>5. App switches screens and prompts the user for a start date, which is defaults to "now". User either changes the start date using a calendar picker or clicks "Ready to Start!"<br>6. A new habit is assigned to the user and they are brought back to their TODO summary page |
