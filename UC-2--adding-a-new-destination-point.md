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
1. Trigget takes to new webpage, create new destination point view (CND view), is opened which contains:
   1. A mandatory textfield for destination point name.
   2. A mandatory textfield for description points.
   3. A upload field for uploading an image or audio files.
   3. A textfield for question about the destination point
   5. A textfield for extra text information.
   6. A textfield for the answer of the question.
   7. A map, where admin can choose the destinations point coordinate (mandatory)
   8. A button "Salvesta".
   9. A button "Tühista".
2. Admin inserts all the info.
3. Admin clicks on "Salvesta".
4. Admin is redirected to a new webpage which contains:
   1. All the information that the user added in the CNG view.
   2. A button "Edit".
   3. A button "New destionation point".
   4. A button "Back to menu".
# Alternate flows
## Alternate flow 1 (AF-1)
1. Same as BF
2. Admin  does not enter anything on some of the mandatory fields or inserts incorrect input.
3. Admin clicks "Salvesta".
4. User is shown corresponding error message on the same page.
5. An error message appears saying "Please choose a valid point of interest!".
## Alternate flow 2 (AF-2)
1. Same as BF.
2. Same as BF.
3. User clicks on "Tühista".
4. User is redirected to the main page of web application.
# Postcondition
Destination point is saved to the database.