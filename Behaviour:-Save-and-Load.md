- When a user performs any action that makes the history map changes, such information should be saved automatically with reference to session id. Some examples: open a page (new node added), highlight text in a page (text added to node).
- User should be able to view all of his sessions. From his homepage?
- When a user selects a session, the entire session should be reloaded as exactly the last time it opened.

1. MongoDB and Rest API: Save current SenseMap session to the MongoDB using its Rest API 
   - Store complete array (nodes/edge relation) with their information with respect to the session id generated 

1. MongoDB and Rest API: - Retrieve a previously saved SenseMap session from the MongoDB using its Rest API *
   - Fetch the complete information as per the Session ID
   - Display fetch information over the history map 

1. Search session
   - Locate the Keyword inside the database and display the results in a form of list 