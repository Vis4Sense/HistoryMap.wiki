# Participants

Present: Reday, Shaz, Kai

# Agenda (to discuss)

Reday: progress update on login. More discussions in issue #85 https://github.com/Vis4Sense/SenseMapExtension/issues/85

Shaz: progress update on REST API
- Local version of the API
- Hosted MongoDB on mlab
- Hosted Node.js on HEROKU

# Discussion Points

# Action Points

## Login

- Integrate with SenseMap: trigger login once user presses the SenseMap icon in Chrome.
- Test
  - Try to 'simulate', i.e. send the login object returned from Google using Sinon, first.
  - Async testing in Sinon
- Send the user information object to the database through the REST api.

## REST api

- Use the schema of user information object from the Google OAuth to store in MongoDB.
- For the login component to communicate with MongoDB through the REST API
  - Send user information to MongoDB
  - Check if user exist by email address (use 'email address' as user id); use the '_id' internally in MongoDB only.
- A way to authenticate the user when communicating with the MongoDB
  - For example, generating once-off secret key for each user session.
  - Or use the mongo id '_id' as the secret key.
- A document or video of the REST API work so far.
- Move the Heruko nodejs code to SenseMap repository (currently in Shaz's repository)