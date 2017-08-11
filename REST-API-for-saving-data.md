Three set of APIs (a minimal set, only has Create, other Update, Delete added later)
### User
- Create new user (when first login)

### Session
- Create new session

### Action
- Add new action

Database structure
- User table
{
userId, userEmail
}

- Session table
{
sessionId, userId,
actions: [
]
}