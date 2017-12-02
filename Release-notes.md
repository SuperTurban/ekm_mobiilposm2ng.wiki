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

**Access to the mobile application:**

https://github.com/kuldar-daniel/ekmApp_android

**How to install mobileapp:**
* Download apk (from github [find .apk](https://github.com/kuldar-daniel/ekmApp_android)) to your device. 
* On phone enable "unknown sources" from Settings -> Security -> Unknown sources (if not already enabled)
* Install the downloaded apk using file manager

**or**

* Download and install [Android studio](https://developer.android.com/studio/index.html)
* Download or clone [github repository](https://github.com/kuldar-daniel/ekmApp_android)
* Open project in Android studio
* Compile it on your phone or virtual phone created in Android studio
* Open app "ekmApp"

### Iteration 3

[Finished issues](https://github.com/SuperTurban/ekm_mobiilposm2ng/milestone/2?closed=1)

Webapp:  
[Picking coordinates from map](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/69) 

[Active switch for games](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/65) 

[Validation for game creation UI](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/64) 

[Validation for destination creation](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/61) 

Bugs fixed:
 
[Log out bug](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/67) 

[Destination point editing bug](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/61)

**Features:**
* [Finished tasks](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues?utf8=%E2%9C%93&q=is%3Aclosed%20milestone%3A%22Iteration%203%22%20label%3A%22WebApp%22)
* Login/out
* Creating destination points
   * Validation for title
   * Validation for short description
   * Can add a story about the destination
   * Choose coordinates from map
   * Add audio or a picture to a destination point [not finished, taks for that](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/63)
   * Add question about the point for extra credit
   * Add answer to the question (probably multiple choice)

* Creating games
   * Validation for adding a title
   * Description of the game
   * Define as active/non-active (either shows in mobapp or not)
   * Add destination points

**Bugs:**

[Issues](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3Abug)

### Iteration 2
[Finished issues](https://github.com/SuperTurban/ekm_mobiilposm2ng/milestone/1?closed=1)

**Features of mobileapp:**
* Register using username and email
* Input validation on registering
* View base map and able to navigate on it using fingers
* See list of available games to play
* Remove user account and return to registering in Settings menu

**Features of webapp:**
* Log in (bug https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/60)
* Log out (bug https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/62)
* Creating destination points (bugs https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/61, https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/61)
* Creating games (see bug https://github.com/SuperTurban/ekm_mobiilposm2ng/issues/64)

**Bugs:**

[Issues](https://github.com/SuperTurban/ekm_mobiilposm2ng/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3Abug)

**Known bugs:**
* Nothing happens on "Play >". Server side not implemented yet.
* On first load of "Games" menu, network throws exception which is displayed. Have to go back to main activity and then back to "Games" menu to get list of games. Probably backend server problem.
* When you close the app too quickly after new activity starts you might encounter a fatal application crash. Something to do with inflating fragments.

**Other notes:**
* When map is opened, you can get to navigation drawer by swiping from the left to right. No visible button to access navigation drawer is implemented at this moment.
* UI is not final app design rather "proof of functional requirement" at this stage
