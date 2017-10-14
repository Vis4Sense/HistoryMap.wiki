# Participants

Present:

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

Working on Knowledge map and History map simultaneously

Problems using chrome message passing between historyMapPage.js and BrowserProvenace.js ("storeAnnotation" and "ignoreUrl")

CSS code duplicated to increase specificity (using IDs) 

From an [earlier Frontend Meeting Page](https://github.com/Vis4Sense/SenseMapExtension/wiki/Meeting-2017-09-29-Frontend):
- "checking if there is highlighting on a page can only be done after page is fully loaded:
   - idea: let content script send a message to browserProvenance.js after the page is loaded?"

**The loadHighlights only runs after a page is fully loaded.**

Project timeline update

Next meeting time

# Action Points