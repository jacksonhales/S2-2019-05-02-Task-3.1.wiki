# Bugs/To-Do's/Fix-Me's listing
* Game set up - All AI difficulty options set the AI to hard

All choices set difficulty to hard in code, no way to choose medium or easy.

* Game set up - Ships are placed three grid positions down from where the cursor is

Also takes in this input even if the cursor is not on the grid (eg when pressing one of the orientation buttons).

* Game set up - Play button does not work in most cases

Incorrectly displays error about one of the ships being in an invalid grid.

* Game set up - Orientation buttons do not work in some cases

Specifically, buttons exist but both have the same function. Both cause a horizontal orientation and the first will appear highlighted regardless of which is pressed, using the arrow keys does alleviates this issue.

* Game finish - Name selection field does not display correctly with three characters

Field is small enough that the third letter pushes the other two back, only two characters can be seen at a time.

* Game general - FPS display does not work

Goes off screen and does not change beyond startup.

## Current build output
src\DeploymentController.cs(24,19): error CS1031: Type expected
src\DeploymentController.cs(25,19): error CS1031: Type expected
src\DeploymentController.cs(26,19): error CS1031: Type expected
src\DeploymentController.cs(27,19): error CS1031: Type expected
src\DeploymentController.cs(29,19): error CS1031: Type expected
src\DeploymentController.cs(30,19): error CS1031: Type expected
src\DeploymentController.cs(32,19): error CS1031: Type expected
src\DeploymentController.cs(33,19): error CS1031: Type expected
src\DeploymentController.cs(35,19): error CS1031: Type expected
src\DeploymentController.cs(36,19): error CS1031: Type expected
src\DeploymentController.cs(38,19): error CS1031: Type expected
src\DeploymentController.cs(39,19): error CS1031: Type expected
src\DeploymentController.cs(41,19): error CS1031: Type expected
src\DeploymentController.cs(43,19): error CS1031: Type expected
src\GameMain.cs(3,7): error CS1041: Identifier expected; 'static' is a keyword
src\GameMain.cs(3,14): error CS1518: Expected class, delegate, enum, interface, or struct
src\MenuController.cs(36,19): error CS1031: Type expected
src\MenuController.cs(37,19): error CS1031: Type expected
src\MenuController.cs(38,19): error CS1031: Type expected
src\MenuController.cs(39,19): error CS1031: Type expected
src\MenuController.cs(40,19): error CS1031: Type expected
src\MenuController.cs(41,19): error CS1031: Type expected
src\MenuController.cs(42,19): error CS1031: Type expected
src\MenuController.cs(44,19): error CS1031: Type expected
src\MenuController.cs(45,19): error CS1031: Type expected
src\MenuController.cs(46,19): error CS1031: Type expected
src\MenuController.cs(48,19): error CS1031: Type expected
src\MenuController.cs(49,19): error CS1031: Type expected
src\MenuController.cs(50,19): error CS1031: Type expected
src\MenuController.cs(51,19): error CS1031: Type expected
src\MenuController.cs(53,19): error CS1031: Type expected
src\MenuController.cs(54,19): error CS1031: Type expected
src\MenuController.cs(55,19): error CS1031: Type expected
src\MenuController.cs(56,19): error CS1031: Type expected
src\MenuController.cs(58,19): error CS1031: Type expected
src\MenuController.cs(59,19): error CS1031: Type expected
src\MenuController.cs(60,19): error CS1031: Type expected
src\UtilityFunctions.cs(20,18): error CS1031: Type expected
src\UtilityFunctions.cs(21,18): error CS1031: Type expected
src\UtilityFunctions.cs(22,18): error CS1031: Type expected
src\UtilityFunctions.cs(23,18): error CS1031: Type expected
src\UtilityFunctions.cs(25,18): error CS1031: Type expected
src\UtilityFunctions.cs(27,18): error CS1031: Type expected
src\UtilityFunctions.cs(28,18): error CS1031: Type expected
src\UtilityFunctions.cs(29,18): error CS1031: Type expected
src\UtilityFunctions.cs(31,18): error CS1031: Type expected
src\UtilityFunctions.cs(48,18): error CS1031: Type expected
src\UtilityFunctions.cs(49,18): error CS1031: Type expected
