The VS Code IPE extension allows users to combine the experience of using a data science notebook interface with the functionalities of a robust code editor; users can execute code block by block and have both the input code and its output displayed in an output pane. This extension is aimed especially to provide a REPL environment for data scientists in VS Code. Currently, the languages being supported are Python and R. 

(Screenshot of extension)

## Contributions
| Command   | Shortcut     | Action    |
|---|---|---|
| Show Output Pane  | Windows: <br><kbd>Ctrl</kbd>+<kbd>K</kbd>+<kbd>V</kbd><br>MAC: <br><kbd>Cmd</kbd>+<kbd>K</kbd>+<kbd>V</kbd> | Opens a Webview panel on the right-hand side of VS Code. |
| Send Code to Output Window  | Windows: <br><kbd>Alt</kbd>+<kbd>Enter</kbd><br>MAC: <br><kbd>Option</kbd>+<kbd>Enter</kbd> | Executes either the highlighted code or the current line, and displays it in the output pane. |
| Export to Jupyter  | <kbd>F1</kbd> -> *Export to Jupyter*, Button in Webview | Export the cards present in the webview to a Jupyter Notebook file (.ipynb). |
| Import Jupyter Notebook  | <kbd>F1</kbd> -> *Import Jupyter Notebook*  | Import an external Jupyter Notebook file (.ipynb) and convert it to extension cards. |
| Open Output Pane with Existing Jupyter Notebook  | <kbd>F1</kbd> -> *Open Output Pane with Existing Jupyter Notebook* | 
Allows the user a full setup of the Jupyter Notebook session used to execute code. |
| Restart Active Kernels  | <kbd>F1</kbd> -> *Restart Active Kernels* | Restart active kernels in the current session of Jupyter Notebook. |

Whenever a Python or R file is opened, there is button in the editor title bar that displays the output pane. If code has been highlighted, it can also be executed via a right-hand click menu. 

## Actions in the output pane
Can re-order cards, sort cards, change card titles, etc. 

(Several screenshots to explain the features)