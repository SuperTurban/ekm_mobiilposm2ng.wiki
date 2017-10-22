#### [UC-1 - Add a new game](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/UC-1-Add-a-new-game)
**Functional requirement:** [Webapp req-2](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Functional-requirements#webapp)

**Use case description:** Adding a new game.

**The goal of the use case:** To add a new game.

**Primary actor:** The web application user

**Preconditions:**
1. Administrator is logged into the web application
2. The main page of the web application is opened, where there are buttons to log out ("Välju"), to add a new game ("Lisa uus mäng"), add new points ("Lisa uus punkt") and list of games (after every game in the list, there are buttons "Muuda", "Kustuta" and "Aktiveeri/deaktiveeri"). 

**Trigger:** Admin clicks on a "Lisa uus mäng" button in the web application.

### Basic flow (BF)
1. Trigger takes to a new webpage, create new game view (CNG view), is opened which contains:
   1. A mandatory textfield for the game title.
   1. A non-mandatory textfield for the game description.
   1. A mandatory dropdown containing all the points of interests in the database.
   1. A button "Salvesta".
   1. A button "Tühista".
1. User inserts all info.
1. Uses clicks on "Salvesta". (If mandatory fields are empty, then an error message is displayed after clicking "Salvesta")
1. User is redirected to a new webpage, which contains:
   1. All the information that the user added in the CNG view.
   1. A button "Muuda" next to every added game.
   1. A button "Kustuta" next to every added game.
   1. A button "Lisa uus mäng".
   1. A button "Tagasi esilehele".
### Alternative flows
#### Alternative flow 1 (AF-1) "There are no points of interests to choose"
1. A new webpage, create new game view (CNG view), is opened, but no the dropdown of points of interests contains no values.
1. The user inserts a game title and description.
1. The user clicks on "Salvesta".
1. An error message appears saying "Please choose a valid point of interest!".
#### Alternative flow 2 (AF-2) "Cancelling the game creation"
1. Same as BF.
2. Same as BF.
3. Same as BF.
4. The user clicks on "Tühista".
5. The user is redirected to the main page of the web application and no new games appear to the list.
#### Alternative flow 3 (AF-3)
* Trigger: Admin has clicked on "Muuda" button in the main application next to a game that needs to be edited.
1. Trigger takes to a new webpage, edit destination point view (CND view), is opened which contains (partially) prefilled. fields as in BF-1.
1. Admin can insert or change the existing information.
1. Same as BF.
1. Same as BF.
#### Alternative flow 4 (AF-4)
* Trigger: Admin has clicked on "Kustuta" button in the main application next to a game that needs to be deleted.
1. The game has been removed from the list of the games.

**Postcondition:** The game is saved to the database with valid information.
## [UC-2 - Adding a new destination point](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/UC-2--Adding-a-new-destination-point)
## [UC-3 - Join a game](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/UC-3-Join-a-game)
## [UC-4 - Solving a task in a point of destination](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/UC-4-Solving-a-task-in-a-point-of-destination)