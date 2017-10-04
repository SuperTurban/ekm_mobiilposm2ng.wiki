# Functional requirement
[Webapp req-3](https://github.com/SuperTurban/ekm_mobiilposm2ng/wiki/Functional-requirements#webapp)
# Use case description
Adding a new destination point
# The goal of the use case
To add a new destination point that can be used in games.
# Primary actor
Administrator
# Preconditions
1. Admin is logged into the web application
# Trigger
Admin clicks on a "Lisa uus punkt" button in the web application.
# Basic flow (BF)
1. Trigger takes to a new webpage, create new destination point view (CND view), is opened which contains:
   1. A mandatory text field for destination point name.
   1. A mandatory text field for an introductory description for the point.
   1. An upload field for uploading an image or audio files.
   1. A text field for question about the destination point
   1. A text field for extra text information.
   1. A text field for the answer of the question.
   1. A map, where admin can choose the destination's point coordinate (mandatory)
   1. A button "Salvesta".
   1. A button "Tühista".
2. Admin inserts all the info.
3. Admin clicks on "Salvesta".
4. Admin is redirected to a new webpage which contains:
   1. All the information that the user added in the CNG view.
   1. A button "Muuda" next to every added point.
   1. A button "Kustuta" next to every added point.
   1. A button "Lisa uus punkt".
   1. A button "Tagasi esilehele".
# Alternative flows
## Alternative flow 1 (AF-1)
1. Same as BF
2. Admin does not enter anything on some of the mandatory fields or inserts incorrect input.
3. Admin clicks "Salvesta".
4. The admin is shown corresponding error message on the same page.
5. An error message appears saying "Please choose a valid point of interest!".
## Alternative flow 2 (AF-2)
1. Same as BF.
2. Same as BF.
3. User clicks on "Tühista".
4. User is redirected to the main page of web application.
## Alternative flow 3 (AF-3)
* Trigger: Admin has clicked on "Muuda" button in the main application next to a point that needs to be edited.
1. Trigger takes to a new webpage, edit destination point view (CND view), is opened which contains (partially) prefilled. fields:
   1. A mandatory text field for destination point name.
   1. A mandatory text field for an introductory description for the point.
   1. An upload field for uploading an image or audio files.
   1. A text field for question about the destination point
   1. A text field for extra text information.
   1. A text field for the answer of the question.
   1. A map, where admin can choose the destination's point coordinate (mandatory)
   1. A button "Salvesta".
   1. A button "Tühista".
1. Admin can insert or change the existing information.
1. Same as BF.
1. Same as BF.
## Alternative flow 4 (AF-4)
* Trigger: Admin has clicked on "Kustuta" button in the main application next to a point that needs to be deleted.
1. The point has been removed from the list of the points.

# Postcondition
Destination point is saved to the database.