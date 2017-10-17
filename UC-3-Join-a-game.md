**Functional requirement:** [Mobile application req-4](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Functional-requirements#mobile-application)

**Use case description:** Mobile application user joins a game.

**The goal of the use case:** To join a game.

**Primary actor:** The end user

**Preconditions**
1. Mobile application is opened
1. When the user opens the app the first time they have done the following: [View 1](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Prototype)
   1. The user has inserted a username and an email address
   1. The user has clicked a button "Continue".
1. The user is on the main page of the mobile application which contains a map.
1. The user swipes to the right on the screen and the sidebar menu opens. [View 2](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Prototype)

**Trigger:** User clicks on "Join games" in the sidebar menu.

### Basic flow (BF)
1. A list of games is displayed, each item contains: [View 3](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Prototype)
   1. A radiobutton
   1. A title
   1. A game description (which is visible only after the user has clicked on the game title)
1. User clicks on the radiobutton of their chosen game.
1. User swipes to the right to open the sidebar menu and clicks "Open map".
### Alternate flows
#### Alternate flow 1 (AF-1) - "There are no games to join"
1. An empty list is displayed to the user which contains a message: "No games available!".
1. No games can be selected.
1. Same as BF
1. Same as BF.

**Postconditions:** The user can see the joined game's destination points. [View 1](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Prototype)