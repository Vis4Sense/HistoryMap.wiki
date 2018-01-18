# Participants

Present:

# Agenda (to discuss)

## Progress update

### Action Points from last meeting
Humzah
- **Learn touch type** https://www.typingclub.com/
- Separate the context menu code in the background.js into a new js file 'contextMenu.js' and load it in the background.html
  - **Merge/push the changes to the 'rebuild-mvc' branch**.
- Add highlight and annotation to history map.
- The 'others' section of the [[Behaviour: Browser]]

# Discussion Points
Chrome message 'Do not understand messageUndefined' when communicating between background.js and contentScriptController.js for the purposes of loading highlights.

Hypothesis: Each tab will create its own contentScript (model, view and controller). 
Project timeline update

Next meeting time

# Action Points
Humzah
- **Learn touch type** https://www.typingclub.com/
- Test whether the contentScriptModel is created for each individual tab (contentScript), what happens if another tab is opened with another an identical URL? Carry out the test to prove the hypothesis 
- Regardless of the results of the test, move the contentScript model to the background page allowing the model to be shared across all tabs. 
- As a result of the above action point, refactor the 'updateModel' messages to be run directly in the contextMenu.js
- Add highlight and annotation to history map.
- The 'others' section of the [[Behaviour: Browser]]