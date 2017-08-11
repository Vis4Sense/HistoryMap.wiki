Three set of APIs (a minimal set, only has Create, other Update, Delete added later)
### User
- Create new user (when first login)

### Session
- Create new session

### Action
- Add new action

## Database structure
```
{
  userId, userEmail, // meta user information
  sessions: [ // an array of all sessions of the user
    { // first session
      sessionId, // meta session information
      actions: [ // an array of all actions of the session
        { actionId, type, time, etc },
        { actionId, type, time, etc }
      ]
    },
    { // second session
    }
  ]
}
```