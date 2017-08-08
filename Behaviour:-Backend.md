# Login:
* When Sensemap starts, user has the option to login: 
  * If user is already logged in from last time and didn't sign out, user does not need to do anything and will be remained logged in. 
  * If user is not logged in, user can choose to log in or not: 
    *  The User must have a Google Account (for now), to sign in.
  * If user has a google account, ...
  * If user doesn't have a google account, ... (continues with the next point?)
* Using Googles Identity Platform (this is a bit too technical and not quite user 'behaviour'), the User can either Register or Sign in, this will be done in a small separate pop out window. (if user does not have a google account, the registration will be handled by the google?)
* The user can still use Sensemap without logging in. Logging In allows the user to access further features, such as a Save and Load Session ability (it will be better to make it explicit that a pop up message will make this clear to user).
* When there is no Internet Connection, the User won't be able to access Sensemap login (is it possible that user can remain logged in until 'log out'?). Sensemap also requires an Internet Connection to function properly (what the behaviour will be then? Will SenseMap just pops an error message and quit?). 
  * This is not the case with a slow Connection, a slow Connection will just delay the process by taking more time to load.

## Phong's version

*Note: this kind of document should be understandable by and relevant to end users.*

### User authentication
When a user opens SenseMap extension:
- If the user isn't signed in with a Google account yet, a message should be displayed to ask the user to sign in. The message should contain a link/button for Google sign in.
- If the user is already signed in, the user's homepage should be displayed.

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
 