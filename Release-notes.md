**Live environment:** 
[https://ekmweb.herokuapp.com/](https://ekmweb.herokuapp.com/)

email : admin@localhost

password : testpassword

**Starting webapp:**
* Install [MongoDB](https://docs.mongodb.com/manual/introduction/) 3.2 or above
* Install [Node.js](https://nodejs.org/en/) 6.11.4 or above
* Download latest repository from this [github](https://github.com/SuperTurban/ekm_mobiilposm2ng) 
* Start MongoDB server (`MongoDB` or `mongod`)
* make .env file to ekm_mobiilposm2ng direcotry and write in following lines
    * `MONGODB_URI=localhost/test`
    * `PORT=3000`
    * `NODE_ENV=dev`
* Install dependencies (`npm install`)
* `node app.js`
* `cd client` and `npm run dev`

**Access to the mobile application:**

https://github.com/kuldar-daniel/ekmApp_android

**How to install mobileapp:**
* Download apk (from github [find .apk](https://github.com/kuldar-daniel/ekmApp_android)) to your device. 
* On phone enable "unknown sources" from Settings -> Security -> Unknown sources (if not already enabled)
* Install the downloaded apk using file manager

**or**

* Download and install [Android studio](https://developer.android.com/studio/index.html)
* Download or clone [github repository](https://github.com/kuldar-daniel/ekmApp_android)
* Open project in Android Studio
* Compile it on your phone or virtual phone created in Android studio
* Open app "ekmApp"

### Iteration 4

In preparation:

[Terms&conditions from client](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/29)

[Showing leaderboards with different tabs @ mobapp](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/87)

[Shows questions and other tasks when arriving but cant answer yet](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/104)

[User can leave one game (delete its data)](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/120)

[Adding tutorial to use the app](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/121)

[Finished issues](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues?utf8=%E2%9C%93&q=milestone%3A%22Iteration+4%22+is%3Aclosed)

Webapp:

[Three types of questions can be added to a destination point: one aswer in text field, multiple choice or just text filed (without validation)](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/109)

[Media files can be added to destination points](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/105)

[Admin can choose the color of pins on the mobileapp for every game separately](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/112)

[Accessing leaderboards](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/78)

[Accessing users and emails](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/77)

[Showing leaderboards for every game separately and overall](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/80)

Mobile app:

[Added terms and conditions link](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/111)

[Added leaderboard tab](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/84)

[Arriving at a destination point displays short description](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/102)

[Showing destination points as a list](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/74)

[Create user registration UI](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/21)

Bugs fixed:

[Finished bugs](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues?q=milestone%3A%22Iteration+4%22+is%3Aclosed+label%3Abug)

### Iteration 3

[Finished issues](https://github.com/SuperTurban/ekm_mobiilposm2ng/milestone/2?closed=1)

Webapp:  
[Picking coordinates from map](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/69) 

[Active switch for games](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/65) 

[Validation for game creation UI](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/64) 

[Validation for destination creation](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/61) 

* Creating games
   * Validation for adding a title
   * Description of the game
   * Define as active/non-active (either shows in mobapp or not)
   * Add destination points

Bugs fixed:
 
[Log out bug](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/67) 

[Destination point editing bug](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/61)


Known [bugs](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3Abug+milestone%3A%22Iteration+4%22+)

### Iteration 2
[Finished issues](https://github.com/SuperTurban/ekm_mobiilposm2ng/milestone/1?closed=1)

**Features of mobileapp:**
* [Register using username and email](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/71)
* [Input validation on registering](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/25)
* View base map and able to navigate on it using fingers
* [See list of available games to play](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/73)
* [Remove user account and return to registering in Settings menu](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/116)

**Features of webapp:**
* Log in ([bug](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/60))
* Log out ([bug](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/62))
* Creating destination points ([bugs](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/61))
* Creating games (see [bug](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/64))

**Known bugs:**
[Issues](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues?utf8=%E2%9C%93&q=milestone%3A%22Iteration+3%22+label%3Abug+on+3%22)
* Nothing happens on "Play >". Server side not implemented yet.
* On first load of "Games" menu, network throws exception which is displayed. Have to go back to main activity and then back to "Games" menu to get list of games. Probably backend server problem.
* When you close the app too quickly after new activity starts you might encounter a fatal application crash. Something to do with inflating fragments.

**Other notes:**
* When map is opened, you can get to navigation drawer by swiping from the left to right. No visible button to access navigation drawer is implemented at this moment.
* UI is not final app design rather "proof of functional requirement" at this stage
