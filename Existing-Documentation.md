# Documentation

## External

### README.MD

* Basic startup and running instructions.
* Little information, grants no understanding of inner workings.
* weird .MD format.
* Might keep to modify later.

### contributors.txt

* Small list of contributors.
* No documentation or information.
* Functionally useless, will keep and format.

### out.log

* Contains some generic copyright and ToS stuff from Microsoft about .NET.
* More importantly, contains a line about an error in battleships\src\UtilityFunctions.vb.
* Will verify error and its effects.

### .gitignore

* No-name file in root
* Contains 4 lines: 
"bin
tmp
out.log
.DS_Store"
* Unknown purpose or use

## In-Line

### Common issues

The following issues tend to occur somewhat commonly in the .vb documents found within the /src directory:
* Lack of comments for large portions of code.
* 2-3 line comments covering code blocks larger than 50 lines.
* Comments size is inconsistent, being as large as the code they cover or barely a fraction of it.
* Executable lines commented out for unknown reasons.
* Inconsistent comment style.

### Other notes

The files in /src/Model were largely fine to an almost uncanny extent. I only found issue with small snippets I though should *maybe* have a few extra comments along with a dry patch in /src/Model/SeaGrid.vb.

### /src/DeploymentController.vb

* Suffers heavily from commented out code.
* Majority of comments too small and vague to be useful.

### /src/DiscoveryController.vb

* Somewhat reasonable comments, still probably needs more of them.

### /src/EndingGameController.vb

* Seems okay.

### /src/GameController.vb

* A lot of reasonable comments.
* A few uncommented areas that need them.

### /src/GameLogic.vb

* Simple comments for a simple file.

### /src/GameResources.vb

* Heavy sufferer of inconsistency.

### /src/GameState.vb

* 47 line file.
* 10 lines of executable code.

### /src/HighScoreController.vb

* Seems okay.

### /src/MenuController.vb

* Lot of "button was clicked, did action".
* May need cleanup due to redundancy and vagueness.

### /src/UtilityFunctions.vb

* Inconsistent.
* Lower half of file contains multiple new subroutines with no comments

## Recommendations 

### For changing

* XML styling should be modified in favour of a less jarring convention.
* Inline comments should be inserted to aid in understanding.
* Format will need to be changed as C# doesn't accept ''' as a comment.

### For keeping

* The idea of having a summary, remark, parameter and return clearly marked in comments.
* Certain comments or entire files are fine as is for the moment.
