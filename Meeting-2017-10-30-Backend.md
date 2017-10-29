# Participants

Present: Kai, Shaz, Reday

# Agenda (to discuss)

## Progress update

### Action Points from last meeting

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

# Discussion Points

- Issues in regards of sensemap Structure


# Action Points

