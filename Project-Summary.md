[Requirements](https://courses.cs.ut.ee/2017/tvp/fall/Main/Final)

### Introduction
Our team built a mobile application called "Sadarada" for Estonian Literature Museum. The game idea is to introduce Estonian legends and folklore stories in a playful way so that people don't have to go to archives. The Android app makes it competitive and the stories accessible to everyone. Employees of the ELM can make different games (using specially developed web application) consisting of various geographical locations with interesting local folklore connected to it. Players (using the mobile app) have to reach the destinations to access the stories and answer some questions, after which they receive points accordingly. There are leaderboards for every game and overall leaderboard to compare with others.

### Overview
The web application was written using Node.js. It can be accessed only by ELM employees.
* They can insert locations there (in "Mängude sihtkohad" tab) that has a text field for a name (to later find it in games tab); text field for description of the location; text field for information (shown in mobile app after reaching there); a map, where the coordinates must be chosen; field, to add media files (audio or pictures); and a choice, whether to choose multiple choice question, quiestion with a certain answer of question with creative answer, where there are fileds for questions and correct answers (in any).
* They can make games (in "Mängud" tab) where they must insert a name of the game; a short description what the game is about; they can activate or deactivate the game (whether its seen by users in mobile app); choose the colour of the markers on the map (if they want to distinguish different games); add as many locations (previously added) to the game as they wish.
* Check the leaderboards and contact players (in "Edetabelid" tab). This tab has various tabs where employees can access the overall leaderboard as well as separate leaderboards for every game. Leaderboards show the username, how many points did the user already receive in this game and the email. Employees can contact the best performing players.

The mobile application was developed using Android Studio and is soon uploaded to Google Play Store, where everyone can download it.


### What went well
### What could be improved
### Future