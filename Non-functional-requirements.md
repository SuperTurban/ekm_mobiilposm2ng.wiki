## Web application
1. ~~If the administrator sends an email to a user in the web application, the email should be delivered in less than 10 seconds.~~ Admin sees the emails in the leaderboard and can choose to send email through the app or using a personal email account.
2. The web application should support Google Chrome version 50 or newer version.
3. The web application should support screen resolutions from 1280x720 to 2560x1440.

## Mobile application
4. The mobile application should support Android 4.0 (API level 14) and newer version.
5. The game leaderboard is updated in less than 10 seconds when there are new maximum scores in the database.
6. The mobile application supports Estonian language.
7. ~~Game player should be able to visually distinguish between different game destination points on map and whether they are close to one or not.~~ The client does not require the points to be distinguishable but there is an option to create pins with different colour that client can choose while making/changing a game.

# Testing the requirements
## Web application
2.1 Tested with Google Chrome 50.0.2661.75 and works well
![](https://github.com/SuperTurban/ekm_mobiilposm2ng/blob/protokollid/Chrome50.PNG)
2.2 Tested with Google Chrome 48.0.2564.97 and works well
![](https://github.com/SuperTurban/ekm_mobiilposm2ng/blob/protokollid/chrome48.PNG)
2.3 Tested with Google Chrome 63.0.3239.84 and works well
![](https://github.com/SuperTurban/ekm_mobiilposm2ng/blob/protokollid/chrome63.PNG)
3.1 Tested with resolution 1280x768 and works well
![](https://github.com/SuperTurban/ekm_mobiilposm2ng/blob/protokollid/res1280x768.PNG)
3.2 Tested with resolution 2560x1440 and works well
![](https://github.com/SuperTurban/ekm_mobiilposm2ng/blob/protokollid/res2560x1440.png)

## Mobile app
4. Android Studio doesn't let users create Android 4.0 device but 4.4.2 was tested. Tested on Android 7.0 and 8.0 as well
5. Leaderboard is updated but has some bugs.
6. App is in Estonian

![](https://github.com/SuperTurban/ekm_mobiilposm2ng/blob/protokollid/eestikeelne.png)

### Load tests
Päring punkti sisestamiseks.
![](https://github.com/SuperTurban/ekm_mobiilposm2ng/blob/master/mockups/saveDesPoint.PNG)

Päring kasutajate mängude pärimiseks.
![](https://github.com/SuperTurban/ekm_mobiilposm2ng/blob/master/mockups/getUserGames.PNG)

