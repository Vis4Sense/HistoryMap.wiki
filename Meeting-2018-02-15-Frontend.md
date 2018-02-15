# Participants

Present:

# Agenda (to discuss)

## Progress update

### Action Points from last meeting
Humzah

- **Learn touch type** https://www.typingclub.com/

- Clean up the code and merge the changes to the 'rebuild-mvc' branch.

- Add highlight and annotation to history map.
  - Clicking on the highlighting shows the option to delete it, which will also remove the text from the history map node.
  - User can right-click an image on a webpage then choose 'highlight' from the right-click menu. The selected image will then be saved to the node for this webpage in the history map and displayed under the title, above the highlighted text.
  - The annotation will also show in the history map node, together with the text highlight.
  - Add 'annotation' as an additional 'embedded node' in historyMap, instead of replacing the existing 'highlighting' embedded node.

- The 'others' section of the [[Behaviour: Browser]]
  - If the tab was closed, a new tab will open, but no new node is created in history map.After this, child node is added to the node as usual


# Discussion Points

Is the requirement of splitting the annnotation and highlighting node still required, presumably it was implemented that way to shorten really long segments of highlighted text but to also give context and meaning to the user (instead of using "..."). 

potential issue: A tab with highlights is closed, one of the highlights is clicked on history map, however 2 additional nodes are created, one which represents the 'new tab' tab, the other which contains the url of the highlight I clicked on

Project timeline update

Next meeting time

# Action Points

## Humzah

- Add 'annotation' as an additional 'embedded node' in historyMap, instead of replacing the existing 'highlighting' embedded node.
- Show the entire highlighted text when mouse over a truncated highlight text in a historyMap node.  
- Bug: 'potential issue' above.
- HistoryMap node fontella icons.
- Clean up the code and merge the changes to the 'rebuild-mvc' branch.