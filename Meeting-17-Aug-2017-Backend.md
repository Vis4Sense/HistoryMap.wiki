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