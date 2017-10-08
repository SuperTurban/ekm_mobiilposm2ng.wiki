**Functional requirement:** [Mobile application req-4](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Functional-requirements#mobile-application)

**Use case description:** Mobile application user joins a game.

**The goal of the use case:** To join a game.

**Primary actor:** The end user

**Preconditions**
1. Mobile application is opened
1. When the user opens the app the first time then they have done the following:
   1. User has inserted a username and an email address
   1. User has clicked button "Alusta".
1. User is on the main page (MP) of the mobile application which contains:
   1. Button "Ava kaart"
   1. Button "Liitu mänguga"
   1. Button "Vaata edetabeleid"

**Trigger:** User wants to join a new game.

### Basic flow (BF)
1. User clicks on "Liitu mänguga".
1. A list of games is displayed where each item contains:
   1. A game title
   1. A radiobutton
1. The list also contains an "X" button.
1. User selects a game in the list and clicks on the radiobutton.
1. User clicks on button "X".
1. The list of games closes and the user is back on the MP view.
### Alternate flows
#### Alternate flow 1 (AF-1) - "There are no games to join"
1. Same as BF.
1. An empty list is displayed to the user which contains a message: "Mänge pole veel lisatud.".
1. User clicks on button "X".
1. The list view closes and the user is back on the MP view.

**Postconditions:** When the user opens the map, they can see the joined game's points of interest.