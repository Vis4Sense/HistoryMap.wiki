# Participants

Present: Kai, Shaz, Reday (maybe ((due to sickness))) and Humzah

# Agenda (to discuss)

## Progress update

### Action Points from last meeting

Shaz
- add the `parentTabId` and `from` to the mongodb node schema.
- Generate a secret key for a session once user is logged in/authenticated.
- find a way to access the mongodb on mlab remotely.

Reday
- Create a github issue about 'nodes only added to the first session'.
- Remove the save/load code from the 'login' branch and merge the 'login' branch with 'rebuild'

Kai 
- Code refactoring 
  -  reorganise files by by 'module' not 'file type'
  - turn existing code into modules: history map, login, knowledge map, etc.
  - new 'data' component using the REST API and Chrome Storage API (not HTML5 local storage)

# Discussion Points


# Action Points

Shaz:
- Create a function for checking dynamic key so it can be used in REST API functions.

Reday
- Store user name and profile picture locally using local storage, chrome storage api, or cookie.
- call the code in background.js to create the history map window (using a chrome message `chrome.runtime.sendMessage(message,responseCallback)`?).
- move to code for save and load to historyMapData.js.

Humzah
- Ask phong the possibility of making annotation as node attribute instead of new node.
- Move the code for highlighting/annotation to its own 'view' and 'controller' file.
- create a 'model' for content script to keep data (in memory)
- send annotation and highlight data from the contentScript MVC to historyMap mvc via ~~background page d3 dispatch~~ `chrome.runtime.onMessage.addListener(function(request, sender, sendResponse)`.
- move the User Browser code to the latest rebuild-mvc (create a new branch of rebuild-mvc) and make it into a separate MVC.