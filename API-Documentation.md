# API Endpoints Documentation

### Frontend Payload Format

**All request payload data must be wrapped inside `data` object (req.body.data)**\
Ex-
```json
{
  "data": {
    "volumeId": "...",
    "status": "..."
  }
}
```

### API Response Format

```json
{
  "success": true/false,
  "message": "...",
  "data": {
    // optional response data
  }
}
```

<br>

<br>

## API Routes:

- ### [Auth](Auth)
- ### [Profile](Profile)
- ### [Collections](Collections)
- ### [Reading List](Reading-List)
- ### [Blogs](Blogs)
- ### [Discussions](Discussions)
- ### [Character Chats](Character-Chats)
