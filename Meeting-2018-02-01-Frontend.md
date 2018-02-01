# Participants

Present:

# Agenda (to discuss)

## Progress update

### Action Points from last meeting
- **Learn touch type** https://www.typingclub.com/
- Test whether the contentScriptModel is created for each individual tab (contentScript), what happens if another tab is opened with another an identical URL? Carry out the test to prove the hypothesis 
- Regardless of the results of the test, move the contentScript model to the background page allowing the model to be shared across all tabs. 
- As a result of the above action point, refactor the 'updateModel' messages to be run directly in the contextMenu.js
- Add highlight and annotation to history map.
- The 'others' section of the [[Behaviour: Browser]]

# Discussion Points
- ContentScript model has been moved to background.js
- Annotations can be added and removed to/from the model
Project timeline update

Next meeting time

# Action Points

Humzah
- Create a simple extension to make sure the messaging between contentScript and background page is working, or find a simple chrome extension highlighting example.

Kai