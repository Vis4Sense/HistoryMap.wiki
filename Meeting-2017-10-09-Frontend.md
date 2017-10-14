# Participants

Present: Humzah, Kai

# Agenda (to discuss)

## Progress update

### Action Points from last meeting

Humzah
- give special class name to the annotation button so it will not be over-written by the webpage css. 
  - will need to set the button (box) size, otherwise it will use the formatting css from the page.
- finish the 'others' section of browser behaviours.
  - Things described in the Discussion Points
- start the work on the history map features described in [[Missing Features for Online Study]]

Kai
- Create the behaviour description for the history map

# Discussion Points

We will add a new array to the `node` object to record every time it has been visited only when
- the first time the URL is visited
- any following time the URL is visited by clicking its node in history map
- or by selecting 'reopen closed tab' from the right-click menu

This is different from entering the same URL again, which will create another node in history map

Open-source SenseMap

Moving `core.js` to background/event script.

Project timeline update

Next meeting time

# Action Points

Humzah
- check with Jaab about using SenseMAP as final year project
- give special class name to the annotation button so it will not be over-written by the webpage css. 
  - will need to set the button (box) size, otherwise it will use the formatting css from the page.
- saving the highlights and annotations using the REST API https://github.com/Vis4Sense/SenseMapAPI/wiki
- to make the removal of highlighting/annotation apply in other tabs with the same URL.
- update existing nodes (in the `nodes` array) with the same URL with the newly added highlight/annotation.
- A duplicate new node is created in history map when a node, whose tab is closed, is clicked.
  - Idea: let historyMapPage send a message to `browserProvenance.js` when a node is clicked, so browserProvenance can check it in the onTabCreated function and doesn't create a new duplicated node in history map.
- Move all the code, such as those currently in `browserProvenance.js`, that relates to highlight/annotation to `hightlight.js`.

Kai
- Move the data part of the `core.js` to the background page.