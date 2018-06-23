# Manual testing
Proper operation can be seen through key stages in a demonstration video linked below. These stages have been tested manually. Currently, there are 26 stages to confirm proper operation. These have been split into 5 main categories:

[![Demonstration Video](https://j.gifs.com/9QzNzx.gif)](https://www.youtube.com/watch?v=amuV0z9eVg4)


## Interface
* Interactive Execution
* Reorder Cards
* Collapse and Expand Inputs and Outputs on the Cards and the Card itself
* Delete and Undo Deletion of Cards
* Edit Titles of Cards
* Search Cards
* Regular Expression (RegEx) Search
## Outputs
* Render Images
* Render SVGs
* Render Tables
* Plot Graphs
* Support for Library Functions
* Render and Edit Markdown cards
* R Support
* Latex Support
* PDF Support
* Interactive Output Pane
* GeoJSON Support
## Data Analysis
* Example Usage
## Smart Imports
* Automatically Detect and Import Modules/Libraries
* Automatically Detect and Install Dependencies
## Jupyter Integration
* Select Multiple Cards to Delete
* Export Cards to Jupyter
* Import Jupyter Notebooks
* Re-Order Imported Jupyter Cells
* Export Modified Cells back to Jupyter

# Unit tests 

The front-end (user interface) and backend (background logic) side of the application have 46 and 24 unit tests written for each respectively, for a total of 70 tests.

These tests are used to ensure functionality of each individual (unit) module. For example, ensuring that a particular component works on its own is of paramount importance when debugging an issue, especially when multiple components depend on one another. Having the knowledge that one component works fully can speed up the debugging process dramatically.

Furthermore, these tests were used in a continuous integration process. These enabled each individual to fully test their code before integrating it with the main branch, ensuring there were no bugs. An example would be running these tests after developing the desired feature, and checking if the tests still pass. This established a baseline of functionality for the application, as each test would have to be passed before it could be merged with the main branch.


## Front-end

### AnsiColorizePipe
* Does not modify string
* Does not modify plain text
* Renders foreground colors
* Renders multi-attribute sequences
### CardComponent
* Card component should be created
* OnMove emitter should output inputted string when function is called
* Selecting card should emit true via onSelect event emitter
* When select button is clicked select function should be called
* When delete is clicked onDelete event emitter should emit
* When clicking up should call move() with arguments "up"
* When clicking down should call move() with arguments "down"
* When clicking editing title editing title property should change
* Clicking collapse button should set ediing title to be false
* After editing title, pressing enter should set editing title to false
* After editing title, pressing esc should set editing title to false
* When clicking accept button the title property should be false
* When clicking card collapse button card.collapse property should change
### CustomMarkdownComponent
* Clicking startEdit should set editing markdown to true
* Clicking cancel button should keep card source code
* Clicking finished markdown button should set editing markdown to false and modifies source code
### HighlightPipe
* Highlights single character
* Highlights single word
* Highlights case-insensitive single character
* Highlights case-insensitive multiple word
* Highlights simple regex query
* Highlights simple regex query with no flags
* Highlights regex special characters
### MathComponent
* $ Characters should be replaced with space
* Normal Characters should not be replaced
### PreviewPipe
* Case length = 0
* Case length = 50
* Case length = 51
* Case length = 101
### RegexService
* Regex query should return null if search query is a normal string
* Regex query should return null if search query is a normal string, even with slash at front
* Regex query should return null if search query is a normal string, even with slash at end
* Regex query should return regex expression if search query is enclosed /.../, with no flags
* Regex query should return regex expression and flags if search query is enclosed /.../flags
### ToolbarComponent
* Toolbar component should be created
* Filters should be initialized to all true at startup
* EventEmitter emit given search query and filter state
* Toolbar should contain text: plain text
* Search input should bind to the searchQuery variable
* Checkboxes should be intialized to be true once user has entered value in search
* Checkboxes should be be linked to filterstate variable
* Eventemitter should emit inputted search query once query has been inputted


