# Progress Report 3 (Weeks 5-6)
### Summary
Following from the last progress report there has been 10 team meetings and 2 client meetings, hence in this report we have summarised key milestones and feedback we have received from Microsoft.
### Milestones
* Created a final working version of the extension and called it neuron 
* Microsoft said there may be the possibility of working on the extension with them in the near future 
* Finished and submitted the leaflet deliverable
* Finished and printed the poster for the hack booth presentation
* Many special materials have been ordered and organised to create a professional hack booth presentation which hopefully stands out
* Added 3 features that Microsoft had suggested and they were pleased with the results
* Created a special 5-minute demonstration video as bonus work for Microsoft, which goes through how to use each feature step-by-step. We will show the video at the hack booth presentation.
* A total of 97 Github issues have been solved, the final 6 Issues are for testing, optimization more features:
    * Microsoft Suggestion: Turn comments at top of selection into markdown for a card enhancement 
    * Testing: Backend backend testing
    * Investigate Jupyter application/* MIMEs backend frontend
    * syntax highlighting of input code enhancement frontend
    * save and restore state backend frontend ui
    * optimising memory usage (destroying cards when hidden) frontend
* Github Repository will be made public for hack booth presentation on June 14th
* Received 16 responses on end-user survey, which gave very useful feedback for us to tailor our User Interface design and implementation of features. Generally, users were ‘very impressed’ with the product and some preferred it to software environments they currently use, which was very encouraging. 
### Client Meeting 2
Progress since last client meeting
•	Went through all implemented features on alpha version via screen share on Skype
•	Fixed a white-space preservation issue regarding line spacing on python card which was working but stopped after a fix. An Issue was raised on GitHub and a unit test was created in response.
Suggestions from Microsoft
•	add search output option for users
•	add button for export to jupyter
•	asked about infer card names algorithm; the choice of algorithm was a question included in user survey
•	add 'restart kernel' button if it crashes
•	add 'import jupyter notebook' feature into editor, inject individual cards into a python file
•	load notebook and re-export option - ask the users, could be unprompted in most cases. The general concept - make it easy to edit a .ipynb file in editor and go between jupyter and the extension
•	add ability to have spreadsheets and grid control, not just data frame viewing but manipulations
•	add options for user to disable or enable features
Summary of Q&A with Microsoft
•	How is the output rendered? - Microsoft
o	Objects are taken from integrated jupyter kernel and we render the html
•	How efficient is the extension? - Microsoft
o	We Injected loads of cells to stress test and pushed extension to its limits until it crashes and monitored memory usage. The plotly library slows down on stress test, but we can have up to 500 card instances before the slow down.
•	Why was an export to browser function requested? - The Team
o	VS Code guidelines prohibit dual windows which can help compare multiple plots and maximize screen real estate. They don't care if it is in jupyter or a standard browser, its more about using multiple screen real estate and comparing things side by side.
•	What do we call the extension? - The Team
o	VS Code Interactive Programming Experience is the internal high-level Microsoft name, we can come up with a code-name for the extension
•	How tightly should we couple to the Jupyter Kernel?
o	The extension should be agnostic of back-end to the user. The extension has loose coupling to a particular language which is good because it can switch between languages easily. Being tightly coupled to Jupyter is fine, because Azure Notebooks uses Jupyter Kernel.
General Comments
•	Extension is 'fantastic' and lots of potential to add more useful functionality
•	Set up weekly meetings as deadlines approach
•	Send e-mail when the next extension pre-release is ready on GitHub
•	Contacted Lee Stott about presentation, he provided some guidance about Microsoft branding and presentation
Client Meeting 2
Progress since last meeting
•	Went through new features added in Beta Version
•	Went through fixed issues
Suggestions from Microsoft
•	Talked about suggestions Microsoft have given on Github - Most of them have been solved.
•	Bonus video demonstration is still in progress and will be used as a user guide which will be presented at the hack booth presentation
•	Fix the markdown import, a GitHub issue was raised in response. Notebooks.azure have loads of examples for more complicated examples
•	Visualise testing by measuring memory consumption via plot of it over a period of time. They want to see a test that fails if something is changed.
General Comments
•	The extension is something that could be popular in the future like Haskell extension from UCl last year.
•	We can publish this wiki as open for the presentation
•	It may be a possible to continue working on this project in the future with Microsoft

### Next steps
* Finalize preparations for Hackbooth Presentation on June 14th
* Start supplementing Documentation with the relevant content we have created on google drive
* Start adding to personal portfolio deliverable
* Close remaining GitHub Issues for greater enhancements 