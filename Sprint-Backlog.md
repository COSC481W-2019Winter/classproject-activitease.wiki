 _To mark a task done on the current sprint, bold your name next to your allotted task._

## Sprint for 3/28:
- Timer fully functional (J)
- Timer has ticking animation (J)
- Retrieving and populating an interest page using RoomDB (J) 
- Have ActivitEase interests trigger phone push notifications (B E)
- Preset amount of notifications go off, the number of which are set from the user. (B E)

## Sprint for 4/5 

- Timer Refactoring (Jon)
- Everyone comment code 
- Optimize Timer code (Jon)
- Get data linked to timer (Jon) 
- Make timer display correct time (Drew)
- Refactor Edit Interest (Anthony)
- Update notifications to current version of android (Ben, Erik) 
- UI for activity adjusted (Matt)
- Refactor Add_Interest (Matt)
- Add Interest page takes you back to home page (Matt)
- Container on home page for interests, populated with database info (Matt)
- FAQ Page requirements (Erik) (Ben)
- About this App requirements (Erik) (Ben)
- Settings page takes you somewhere (Ben)
- Removing Interest page from navigation drawer (Matt)



## Sprint tasks for later:
- Revise InterestFragment ()
- On the Add Interest page, selecting the period span spinner should trigger the keyboard to collapse.
- The Add Interest page sends the user to the home page after submitting a new interest.
- Ensure that a new interest cannot have the same name as a previous one.
- Find alternative to button for interest page directory, that can show multiple data values.

## Tasks finished:
- Go through the User class, and see if there are any implementable or valuable methods inside that can fit with the RoomDB architecture. **(A)**
- Build architecture for Room DB and make it functional with MainActivity **(M)**
- AddInterestFragment class for accessing Room DB **(M)**
- Adding an interest using RoomDB **(M)**
- Adjust the add interest xml so that the number of notifications are easily entered. **(M)**
- Edited ReadMe to account for openGL library and Room Persistence Library dependencies **(J M)**
- Geometry of timer, using openGL **(J)**
- Having the ability to view Room database files **(A)**
- Researched how to do subtables with Room, in order to have custom set notification times **(A)**
- Geometry of timer, using openGL **(J)**
- Refactor and comment new Room database code **(M)**
- Populate the home page with all added user information **(M)**
- Create a try catch block to prevent crashes on the Add Interest form, from users not filling out the entire form **(D)**
- Test and debug the Add Interest catch block as needed **(M)**
- Highlight activity when selected on home page **(B)**
- Write a method to trigger a static notification **(B E)** 
- Add a timerRunning boolean variable to the database **(M)**
- Added notification times to the interest table, and implemented getter and setter methods to update all interest times at once, rather than manually getting and setting each individual notification time. **(M)**
- Deleting an interest using RoomDB **(D)**
- Test for edit interest **(D)**
- Editing an interest using RoomDB **(A)**
- Test for delete interest **(A)**
- Adding a new interest creates a button on the home page for that interest. **(M)**
- An interest's button on the home page sends the user to that interest's interest page. **(M)**
- Integrate equation to calculate how to split up the notifications within a sensible distance from each other. **(M)**