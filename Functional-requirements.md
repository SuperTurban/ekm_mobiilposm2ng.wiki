## Webapp
1. Administrator should be able to log in. [UC-1](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-1---add-a-new-game) [UC-2](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-2---add-a-new-destination-point)
1. Administrator should be able to create games. [UC-1](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-1---add-a-new-game) 
1. Administrator should be able to create destinations and add destinations to a game. [UC-2](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-2---add-a-new-destination-point) 
1. Administrator should be able to select coordinates from a map. [UC-2](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-2---add-a-new-destination-point)
1. Challenges are questions or some other tasks like uploading a photo(?). Questions have answers, that administrator should be able to enter. [UC-2](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-2---add-a-new-destination-point)
1. Administrator should be able to edit destinations. [UC-2](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-2---add-a-new-destination-point)
1. Administrator should be able to activate/deactivate games. [UC-1](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-1---add-a-new-game) 
1. Administrator should be able to see leaderboards. [UC-5.1](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-51---checking-the-leaderboard-on-the-webapp)
1. Administrator should be able to log out. [UC-1](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-1---add-a-new-game) [UC-2](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-2---add-a-new-destination-point)
1. Administrator should be able to get the contacts of a user. [UC-5.1](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-51---checking-the-leaderboard-on-the-webapp)

## Mobile application
1. User shall choose a username and an email when opening the app the first time. [UC-3](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-3---join-a-game)
   1. The user can't continue if username and email haven't been inserted.
1. User should see a map which contains points of destination and should be able to navigate to them. [UC-3](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-3---join-a-game)
   1. If the user has joined more than 1 game, then points of destination of all games are displayed at once on the map.
   1. If the user has completed a task in a point of destination, then the point of interest will not be displayed on the map. [UC-4](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-4---solving-a-task-in-a-point-of-destination)
1. When the user clicks on a point of destination, a popup appears which contains a title, photo and a short description of the place.
1. User should be able to join at least one game. [UC-3](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-3---join-a-game)
1. User should be able to see a real-time leaderboard for each game. [UC5.2](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-52---checking-the-leaderboard-on-the-mobile-app)
   1. User doesn't have to join any games in order to see the leaderboards.
   1. A leaderboard contains top 10 users who have gathered the most points in a game.
   1. The leaderboard contains information: user's username and their points.
1. When the user has reached a destination point, the user should be able to read a text paragraph about the destination point. [UC-4](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-4---solving-a-task-in-a-point-of-destination)
1. When the user has reached a destination point, the user should be able to listen to an audio clip about the destination point. [UC-4](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-4---solving-a-task-in-a-point-of-destination)
1. User should be able to re-play and scroll the audio clip.
1. When the user has reached a destination point, the user should be able to see (a) picture(s) about the destination point. [UC-4](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-4---solving-a-task-in-a-point-of-destination)
1. User should be able to get a task after the information is skipped by the user (All possible task types are defined in functional requirements of the web application). [UC-4](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-4---solving-a-task-in-a-point-of-destination)
1. The user is able to choose if they want to see destination points of all games or some particular games on the map.
1. The user should be able to turn on notifications from the app.
    1. The notification will let the mobile app user know when they are close to a point of destination.