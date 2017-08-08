When Sensemap starts, user has the option to login: 

* If user is already logged in from last time and didn't sign out, user does not need to do anything and will be remained logged in. 

* If user is not logged in, he/she can choose to log in or not: 
  * If user chooses to **not** login, he/she can still use SenseMap. 
    * There will be a message saying that no progress can be saved. 
    * There is a 'login' button if use wants to login later. 

* If user choose to log in for the first time (currently only Google Account is supported):
  * If user has a google account, a (google) authorisation page will be displayed to allow SenseMap access to user google account. 
  * If user doesn't have a google account, a (google) registration page will be displayed to create an account and then grant SenseMap access.
  * Once a user logs in, the 'log in' button become 'log out' button.
  * Once a user is logged in, he/she will remain so until he/she logs out. 

* When there is no internet connection, a user won't be able to use SenseMap or login. A message will be displayed indicating there is no internet and SenseMap won't work.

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
 