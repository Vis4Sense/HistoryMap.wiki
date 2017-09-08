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

## Humzah

- Git
   - Get a better git GUI client; github desktop client is not allowed
   - Read the first three chapters of the git book: https://git-scm.com/book/en/v2
   - Create the proper git branches structures and commit/push them

- Browser
  - Finish text highlighting
  - Image highlighting
  - Annotation
  - Others

- Test
  - History map edge testing: just use sinon chrome to simulate an URL change, i.e., ignore whether it is a link click or typed new url.
 
## Kai
- Look into virtual DOM for sinon testing. 
