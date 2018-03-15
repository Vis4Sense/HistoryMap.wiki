# Participants

Present:

# Agenda (to discuss)

## Progress update

### Action Points from last meeting

- HistoryMap node fontella icons.
- Show the entire highlighted text when mouse over a truncated highlight text in a historyMap node.  
- Add 'annotation' as an additional 'embedded node' in historyMap, instead of replacing the existing 'highlighting' embedded node.
- Bug: A tab with highlights is closed, one of the highlights is clicked on history map, however 2 additional nodes are created, one which represents the 'new tab' tab, the other which contains the url of the highlight I clicked on
  - Create a 'issue' for this bug.
- Clean up the code and merge the changes to the 'rebuild-mvc' branch.
- potentially remove the background icon (use text colour to contrast white background)
- In historymap 'show all' should be the default behaviour for showing 'highlight' and 'annotation' nodes.
- Use native HTML and CSS if jquery doesn't work for the tooltip in history map
- Extract the text using inner html (for each highlight node)

# Discussion Points

Project timeline update

Next meeting time

# Action Points
Humzah: 
1. HistoryMap node fontella icons and commit.
   1. Add the changes to the latest version from the 'rebuild-mvc' brach, rather than merging branches.
   1. The same applies to **all following commit**.
1. potentially remove the background icon (use text colour to contrast white background), so the icon don't appear off-center
1. In historymap 'show all' should be the default behaviour for showing 'highlight' and 'annotation' nodes.
1. Commit: Show the entire highlighted text when mouse over a truncated highlight text in a historyMap node.  
1. Commit: Add 'annotation' as an additional 'embedded node' in historyMap, instead of replacing the existing 'highlighting' embedded node.
1. Extract the text using inner html (for each highlight node)
1. Use native HTML and CSS if jquery doesn't work for the tooltip in history map
1. Bug https://github.com/Vis4Sense/SenseMapExtension/issues/101 : A tab with highlights is closed, one of the highlights is clicked on history map, however 2 additional nodes are created, one which represents the 'new tab' tab, the other which contains the url of the highlight I clicked on
1. Clean up the code and merge the changes to the 'rebuild-mvc' branch.
