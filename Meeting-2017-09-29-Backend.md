# Participants

Present: Shaz, Reday, Kai

# Agenda (to discuss)

## Progress update

### Action Points from last meeting

Shaz: 
- CRUD rest access points (functions) for the session data.
- Have one test spec each for CRUD.
- Test with Heroku.
- Discuss with Reday about the API (functions) for session data

Reday
- continue the testing: how to send the email/password to google+ in the test code
- API for session data. Have a look of the save files from the old sensemap (master branch).
   - the old save file is a bit big; need to reduce the size
   - automatically save every history map change right after it happens.
   - when sensemap starts, user has to choose from an existing session for create a new session.
   - user also has the option to end a session, and then choose a different session or start a new one.
- Discuss with Shaz about the API for sessions.

Kai 

- write down the behaviours of session and saving.
- how to send the email/password to google+ in the test code (with Reday).

# Discussion Points

- Less emphasis on testing

- New weekly meeting time

- Project timeline update

# Action Points

Reday
- Show session name in history map
- user has to login before starting a session
- when user 'pause', the saved nodes are marked with 'invisible' and send to the database.
- make 'start' and 'pause' greyed out (instead of disappear) when not applicable.
- 'load session' and 'new session' button 
- Push the changes.

Shaz
- Finish CRUD api
  - update a node
  - no delete api function! Remove them.
- Push the changes
- Document CRUD api
- Test CRUD api