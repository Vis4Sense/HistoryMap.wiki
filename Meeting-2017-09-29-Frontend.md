# Participants

Present: Humzah, Kai
# Agenda (to discuss)

## Progress update

### Action Points from last meeting

Humzah
- Check if there is any text highlighting/annotation associated with a URL when it is opened.
  - This also means when highlighting/annotation is updated/removed from one tab, other tabs with the same URL will get updated, too.
- create custom css for the buttons and annotation text field.
- ~Finish image annotation (do it later if it is likely to take more than a day).~
- the 'others' section of browser behaviours.
- testing browser behaviours.

Kai 
- look into virtual DOM for browser behaviours testing (with Humzah).

# Discussion Points

- New weekly meeting time
- Project timeline update

- checking if there is highlighting on a page can only be done after page is fully loaded:
   - idea: let content script send a message to browserProvenance.js after the page is loaded?
- A duplicate new node is created in history map when a node, whose tab is closed, is clicked.
  - Idea: let historyMapPage send a message to browserProvenance.js when a node is clicked, so browserProvenance can check it in the onTabCreated function and doesn't create a new duplicated node in history map.
- Add the checking of whether a URL has any highlighting in the addNode function in browserProvenance.js.

~Finish image annotation (do it later if it is likely to take more than a day).~

Spend less time on testing, and leave it to Kai.

# Action Points

Humzah
- give special class name to the annotation button so it will not be over-written by the webpage css. 
  - will need to set the button (box) size, otherwise it will use the formatting css from the page.
- finish the 'others' section of browser behaviours.
  - Things described in the Discussion Points
- start the work on the history map features described in [[Missing Features for Online Study]]

Kai
- Create the behaviour description for the history map