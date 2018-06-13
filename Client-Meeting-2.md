# Summary of Client Meeting 2

## 30th May 2018 17:00-18:00

### Progress since last meeting
* Went through all implemented features on alpha version via screen share on Skype
* Fixed a white-space preservation issue regarding line spacing on python card which was working but stopped after a fix. An Issue was raised on GitHub and a unit test was created in response. 

### Suggestions from Microsoft
* add search output option for users
* add button for export to jupyter
* asked about infer card names algorithm; the choice of algorithm was a question included in survey
* add 'restart kernel' button if it crashes
* add launch instance of jupyter instead of just the file - ask users
* add import notebook feature into editor, inject cards into python file
* load notebook and re-export option - ask the users, could be unprompted in most cases. general concept - make it easy to edit an ipynb file in editor and go in between jupyter and extension

summary questions
output pane - how are we rendering 
inject loads of cells to stress test, push until crash (monitor memory usage)
set up weekly meetings as deadlines approach
browser - compare things side by side
vs code guidelines prohibit dual windows which can help comprare multiple plots so thats why a browser is required - make use of screen real estate. They don't care if it is in jupyter or a standard browser, its more about using multiple screen real estate.
VS Code Interactive Programming Experience is the internal high level Microsoft name
come up with a codename for extension
ability to have spreadsheets and grid control, not just data frame viewing but manipulations
once you type of object in card naming algorithm
user testing for the naming algorithm
be careful about how you word the questions for user testing
options for user to disable or enable features
agostic of back-end - they want loose coupling to language so can switch between language easily
being tightly coupled to jupyter is fine, but python is not, but we are not tightly coupled to python anyway.
they said it was fantastic

plotly has issues with slow down on stress test
but we can have up to 500 card instances before slow down
send mail when we have etension pre realese ready

Contacted Lee Stott about presentation, he provided some guidance about Microsoft branding and presentation
