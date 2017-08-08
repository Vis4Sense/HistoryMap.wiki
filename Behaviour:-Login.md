
## Login (merged Version)

*Note: this kind of document should be understandable by and relevant to end users.*

### User authentication
When a user opens SenseMap extension:
  * He gets to use Sensemap without any issues. On the Right hand screen there will be a button to access the login.
  * The User can either Register or Sign in, this will be done in a small separate pop out window. 
    *  The User must have a Google Account (for now), to sign in.
    * If user has a google account, he can simply sign in.
    * If user doesn't have a google account, it can click on a button to register an Google Account to use for log in.
  * Once Logged in Users can access further features such as Save and Load
  * The user can still use Sensemap without logging in. Logging In allows the user to access further features, such as a Save and Load Session ability. The user will be informed using small annotations.
  * When there is no Internet Connection, the User won't be able to access Sensemap login. 
  * If the user remains logged in and looses connection, Sensemap will remain running, however the user will be unable to save or load his Data. Sensemap also requires an Internet Connection to function properly. Whenever the Connection gets interrupted the user will be informed with a small icon. ( <- What do you think of this ? )
  * This is not the case with a slow Connection, a slow Connection will just delay the process by taking more time to load.

### SenseMap session
- When a user performs any action that makes the history map changes, such information should be saved automatically. Some examples: open a page (new node added), highlight text in a page (text added to node).
- User should be able to view all of his sessions. From his homepage?
- When a user selects a session, the entire session should be reloaded as exactly the last time it opened.

# Other Backend Behaviours (Separate wiki page?)

1. MongoDB and Rest API: Save current SenseMap session to the MongoDB using its Rest API 
   - Store complete array (nodes/edge relation) with their information with respect to the session id generated 

1. MongoDB and Rest API: - Retrieve a previously saved SenseMap session from the MongoDB using its Rest API *
   - Fetch the complete information as per the Session ID
   - Display fetch information over the history map 

1. Search session
   - Locate the Keyword inside the database and display the results in a form of list 
 