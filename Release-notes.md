###  Iteration 2
Live environment: [https://ekmweb.herokuapp.com/](https://ekmweb.herokuapp.com/)
email : admin@localhost
password : testpassword

Features:
* Log in (bug https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/60)
* Log out (bug https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/62)
* Creating destination points (bugs https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/61, https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/61)
* Creating games (see bug https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/64)

Bugs:
[Issues](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3Abug)

Access the mobile application:
https://github.com/kuldar-daniel/ekmApp_android/blob/master/app-debug.apk

How to install:
* Download apk to your device. 
* Enable "unknown sources" from Settings -> Security -> Unknown sources (if not already enabled)
* Install the downloaded apk using file manager

Features:
* Register using username and email
* Input validation on registering
* View base map and able to navigate on it using fingers
* See list of available games to play
* Remove user account and return to registering in Settings menu

Known bugs:
* Nothing happens on "Play >". Server side not implemented yet.
* On first load of "Games" menu, network throws exception which is displayed. Have to go back to main activity and then back to "Games" menu to get list of games. Probably backend server problem.
* When you close the app too quickly after new activity starts you might encounter a fatal application crash. Something to do with inflating fragments.

Other notes:
* When map is opened, you can get to navigation drawer by swiping from the left to right. No visible button to access navigation drawer is implemented at this moment.
* UI is not final app design rather "proof of functional requirement" at this stage
