# Load

- After user logs in, he/she sees a list of saved sessions automatically, if there is any;
- User can continue one of saved sessions by selecting it;
- Or user can start a new session by typing a new session name.
  - This is the only option is there is no saved sessions.
- There is a 'load' button that stops current session and allow user to continue a previous saved session.
  - The UI of the 'load' is the same as that for the session selection after log in.

# Save

- When a user performs any action that changes the history map, such information is saved automatically
  - Some examples: open a page (new node added), highlight text in a page (text added to node).
  - User does not need to do anything, such as selecting save from menu.
- There is a 'pause' button to stop recording user action in history map:
  - User can 'un-pause' to continue the session later;
  - (This is 'implementation' not 'behaviour') Technically, the data ares still saved as usual and the only difference is that they are marked as 'hidden' so don't show up in history map.

# Optional
- Search session: user can search for a saved session using a search field:
  - Only useful for one user when there many sessions, such as 20+;
  - This can be useful later when sessions are shared and it is possible to search other user's sessions. 