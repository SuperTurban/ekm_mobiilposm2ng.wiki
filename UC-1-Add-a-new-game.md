# Functional requirement
REQ-1
# Use case description
Adding a new game with a task on the web application.
# The goal is the use case
The added game can be chosen to play on the mobile application, if activated.
# Primary actor
The web application user
# Preconditions
2. User is logged into the web application
3. The main page of the web application is opened.
# Trigger
* The user wants/needs to add a new game.
# Basic flow (BF)
1. User clicks on button "Lisa uus mäng".
2. A new webpage, create new game view (CNG view), is opened which contains:
   1. A textfield for game title.
   2. A textfield for game description.
   3. A dropdown containing all the points of interests in the database. (to specify)
   4. A button "Salvesta".
   5. A button "Tühista".
3. User inserts a game title, description and chooses a point of interest.
4. Uses clicks on "Salvesta".
5. User is redirected to a new webpage which contains:
   1. All the information that the user added in the CNG view.
   2. A button "Lisa foto".
   3. A button "Lisa pärimuslugu".
   4. A button "Lisa helisalvestis".
# Alternate flows
# Postconditions