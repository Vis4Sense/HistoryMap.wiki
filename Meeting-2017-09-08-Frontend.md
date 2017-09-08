# Participants

Present: Humzah, Kai, Phong

# Agenda (to discuss)

Humzah progress update

# Discussion Points

- Can't do the test for the highlighting.
  - now there is a way to get the 'selection' object from the DOM
  - Still need to figure out how to use 'virtual dom' from sinon-chrome
  - as a backup, test it on a local html page.

- feature: hide highlight text in history map node.
   - Instead of changing the node array to remove the highlight text node, add a 'hidden' flag to the highlight text node, so the 'listToTree' won't create a node in the history map.

# Action Points