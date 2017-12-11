Going to the webpage https://ekmweb.herokuapp.com/#/ and logging in. Logging in works for the created user.

**[UC-1](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-1---add-a-new-game):**

After logging in, the user is in "Mängud" tab.
![](https://github.com/SuperTurban/ekm_mobiilposm2ng/blob/protokollid/m%C3%A4ngud.png)

Clicking on "Uus rada", opens a view to add a new game, where title, description, and destination points can be created. Also, there you can change whether the game is active or non-active (users see it in mobile app or not) and what colour the pins of destination points are on the map in mobile app.

Saving a new game (pressing "Salvesta") without any input gives an error -- the user has to insert at least a title.
![](https://github.com/SuperTurban/ekm_mobiilposm2ng/blob/protokollid/lisa_uus_rada_tyhi.png)

Clicking on "Tühista" button, takes to the main view.

After inserting a title, the game can be created by pressing "Salvesta".

Adding a description and saving again notices user that it has been changed ("Muudetud")
![](https://github.com/SuperTurban/ekm_mobiilposm2ng/blob/protokollid/m%C3%A4ng_muudetud.png)

Changing the title and clicking "Salvesta", changes it on that view but left list changes only, if the tab is changed and gone back to "Mängud" tab.
![](https://github.com/SuperTurban/ekm_mobiilposm2ng/blob/protokollid/muudetud_m%C3%A4ngu_pealkiri.png)

Adding destination points ("lisa pinktid" textbox) and clicking "Salvesta", adds the destination points.
![](https://github.com/SuperTurban/ekm_mobiilposm2ng/blob/protokollid/m%C3%A4ngud_dest_ponts.png)

Deleting the game, by clicking to the red cross next to, removes it from the list, when going to another tab, everything is deleted and it is the same state as before logging in.
![](https://github.com/SuperTurban/ekm_mobiilposm2ng/blob/protokollid/deleted_exists.png)

**[UC-2](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Use-cases#uc-2---add-a-new-destination-point)**:

