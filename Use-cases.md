# Mob app UC-1 - Joining a game
## Aim
Users can choose and join a game
## Primary actor
Users
## Preconditions
1. The user has downloaded the app
2. The user has chosen a username and inserted an email address.
## Steps
App has a list of games, which can be chosen (multiple at a time), to see locations on the map for the games
###Main scenario
1. First time opening the app, it requests to choose a username and optional email or phone number
###Alternative scenario

## Postconditions

## Data received

# Mob app UC-2 - Checking the game leaderboard
## Preconditions
1. The user has chosen a username and inserted an email address.
## Steps
1. Clicking on an icon from the main page redirects to leaderboard
2. Leaderboard has different tabs to check general leaders and leaders of every game

# Mob app UC-3 - Arriving at a destination
## Preconditions
1. The user has chosen a username
2. The user has chosen a game and opened it
## Steps
1. User checks which location to approach
2. User arrives at the destination where a new prompt window opens with stories or pictures about the location

# Mob app UC-4 - Answering a question in the reached destination point
##  Preconditions
1. The mobile app is opened.
2. The user has chosen a username and inserted an email address.
3. The user has joined a game (games) and arrived at the destination 
## Steps
1. The user starts moving from its location to a desired a destination point on the map.
2. When reaching the destination point close enough, a popup appears on top of the map.
3. The user can read/listen/look at info about the reached destination point and scrolls down in the popup until sees a button "To the task" and clicks on it.
4. Popup content is switched to a task view where the user answers the question and clicks "Answer".
5. A notification will be displayed about if the answer was right or wrong. The correct answer is shown as well.
6. The user clicks "Close" to close the popup.

# Web API UC-5 - Creating a new game
## Preconditions
1. Administrator has logged into a web app using required credentials 
## Steps
1. Administrator has chosen the folklore data for a game form their database
2. Administrator adds folklore data to the system and connects with geographical location
3. Administrator links points to a game
4. Administrator can add extra questions to the points for extra credit
5. Administrator activates the game which then appears in mobile app

# Web API UC-6 - Deactivating a game
## Preconditions
1. Game has been created
2. Administrator has a list of games
## Steps
1. Administrator can move an item from activated list to deactivated games list

# Web API UC-7 - Sending an email to a user
## Preconditions
1. Users have entered their email addresses
## Steps
1. Administrator can choose a user to congratulate for extra effort by checking the users email
2. System does not let to send emails from wep API