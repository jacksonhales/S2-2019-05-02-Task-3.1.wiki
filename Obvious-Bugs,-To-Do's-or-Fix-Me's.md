# Bugs/To-Do's/Fix-Me's listing
* Game set up - All AI difficulty options set the AI to hard # FIXED 26/09/19

All choices set difficulty to hard in code, no way to choose medium or easy.

Fixed - Created modified version of AIMediumPlayer to act as easy AI, AI setting choice no longer defaults to hard.

* Game set up - Ships are placed three grid positions down from where the cursor is # FIXED 24/09/2019

Also takes in this input even if the cursor is not on the grid (eg when pressing one of the orientation buttons).

Fixed - Now correctly places ships where player clicks

* Game set up - Play button does not work in most cases

Incorrectly displays error about one of the ships being in an invalid grid.

* Game set up - Orientation buttons do not work in some cases # FIXED 24/09/2019

Specifically, buttons exist but both have the same function. Both cause a horizontal orientation and the first will appear highlighted regardless of which is pressed, using the arrow keys does alleviates this issue.

Fixed - Buttons now correctly function, combined with the incorrect ship positioning fix this also stops ships being moved when clicking outside the tiles to change orientation.

* Game finish - Name selection field does not display correctly with three characters

Field is small enough that the third letter pushes the other two back, only two characters can be seen at a time. However, name input is still (3)

* Game general - FPS display does not work

Goes off screen and does not change beyond startup.

Fixed - Conversion seems to have fixed this