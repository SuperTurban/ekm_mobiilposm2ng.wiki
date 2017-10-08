**Functional requirement**

[Webapp req-2](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Functional-requirements#webapp)

**Use case description**

Adding a new game.

**The goal of the use case:** To add a new game.

**Primary actor:**The web application user

**Preconditions:**
1. User is logged into the web application
2. The main page of the web application is opened.

**Trigger:** Admin clicks on a "Lisa uus mäng" button in the web application.

### Basic flow (BF)
1. User clicks on button "Lisa uus mäng".
2. A new webpage, create new game view (CNG view), is opened which contains:
   1. A textfield for game title.
   2. A textfield for game description.
   3. A dropdown containing all the points of interests in the database.
   4. A button "Salvesta".
   5. A button "Tühista".
3. User inserts a game title, description and chooses at least point of interest.
4. Uses clicks on "Salvesta".
5. User is redirected to a new webpage which contains:
   1. All the information that the user added in the CNG view.
### Alternative flows
#### Alternative flow 1 (AF-1) "There are no points of interests to choose"
1. Same as BF
2. A new webpage, create new game view (CNG view), is opened which contains:
   1. Same as BF.
   2. Same as BF.
   3. The dropdown of points of interests contains no values.
   4. Same as BF.
   5. Same as BF.
3. The user inserts a game title and description.
4. The user clicks on "Salvesta".
5. An error message appears saying "Please choose a valid point of interest!".
#### Alternative flow 2 (AF-2) "Cancelling the game creation"
1. Same as BF.
2. Same as BF.
3. Same as BF.
4. The user clicks on "Tühista".
5. The user is redirected to the main page of the web application.

**Postcondition**

The game is saved to the database with valid information.