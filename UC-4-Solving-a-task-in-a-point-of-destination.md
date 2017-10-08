**Functional requirement:** [Mobile application req-6 & req-10.](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Functional-requirements#mobile-application)

**Use case description:** When the user reaches a point of destination, the user is able to get information and a task about the reached destination.

**The goal of the use case:** User has solved a task by answering a question about the destination.

**Primary actor:** The mobile application user.

**Preconditions:**
1. The mobile app is opened
1. When the user opens the app the first time they have done the following:
   1. The user has inserted a username and an email address
   1. The user has clicked a button "Alusta".
1. The user has selected at least one game to play
1. The user has reached the destination.

**Trigger:** The user reaches a point of destination within the coordinates that are defined for the point of destination.

### Basic flow (BF)
1. A pop-up window opens with information about the place (text, audio, or video)
1. The user can press a button "Edasi", which takes to a next page, or if there is audio or video, can rewind and replay.
1. Next page contains a question or a task. If a question, then there is a textbox or answer choices, if a task, then something has to be uploaded or checked.
1. If the task is completed, "Edasi" button will appear which will close the pop-up window and the main map is seen. 

**Postcondition:** The user gets points for the completed tasks and for compleating the destination. The destination point is marked as completed
