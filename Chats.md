## Chat Routes

### List User's Chats

**GET** `/api/chats`

**Query Parameters (optional):**

* `page=<number>` — Page number for pagination (defaults to 1).
* `limit=<number>` — Number of chats per page (defaults to 10).

**Behavior:**

* Returns all **active** chats of the authenticated user.
* Results are sorted by most recently updated first.
* Messages are excluded from the response for performance (use individual chat endpoint to get messages).

**Headers:**

```
Authorization: Bearer <FIREBASE_ID_TOKEN>
```

**Response Format:**

```json
{
  "success": true,
  "message": "Chats fetched successfully",
  "data": {
    "chats": [ /* Array of chat objects without messages */ ]
  }
}
```

<br>

Sample response:

```json
{
    "success": true,
    "message": "Chats fetched successfully",
    "data": {
        "chats": [
            {
                "_id": "60f1b2c3d4e5f6a7b8c9d0e1",
                "user": {
                    "_id": "6843292c5cc2e9ee0b9bc0a9",
                    "username": "bookworm",
                    "displayName": "BookWorm",
                    "avatar": "https://lh3.googleusercontent.com/..."
                },
                "title": "Can you recommend some sci-fi books?",
                "context": "Looking for book recommendations",
                "model": "gemini-pro",
                "isActive": true,
                "metadata": {
                    "totalTokens": 150,
                    "totalMessages": 4
                },
                "createdAt": "2025-07-26T10:30:00.000Z",
                "updatedAt": "2025-07-26T11:45:00.000Z"
            }
        ]
    }
}
```

---

### Get Chat by ID

**GET** `/api/chats/:id`

**Behavior:**

* Returns a specific chat with all messages if it belongs to the authenticated user.
* Only the chat owner can access their chat.

**Headers:**

```
Authorization: Bearer <FIREBASE_ID_TOKEN>
```

**Response Format:**

```json
{
  "success": true,
  "message": "Chat fetched successfully",
  "data": {
    "chat": { /* Complete chat object with messages */ }
  }
}
```

<br>

Sample response:

```json
{
    "success": true,
    "message": "Chat fetched successfully",
    "data": {
        "chat": {
            "_id": "60f1b2c3d4e5f6a7b8c9d0e1",
            "user": {
                "_id": "6843292c5cc2e9ee0b9bc0a9",
                "username": "bookworm",
                "displayName": "BookWorm",
                "avatar": "https://lh3.googleusercontent.com/..."
            },
            "title": "Can you recommend some sci-fi books?",
            "context": "Looking for book recommendations",
            "model": "gemini-pro",
            "isActive": true,
            "messages": [
                {
                    "_id": "60f1b2c3d4e5f6a7b8c9d0e2",
                    "role": "user",
                    "content": "Can you recommend some sci-fi books?",
                    "timestamp": "2025-07-26T10:30:00.000Z"
                },
                {
                    "_id": "60f1b2c3d4e5f6a7b8c9d0e3",
                    "role": "assistant",
                    "content": "I'd be happy to recommend some excellent sci-fi books! Here are a few classics and modern favorites...",
                    "timestamp": "2025-07-26T10:30:15.000Z"
                }
            ],
            "metadata": {
                "totalTokens": 150,
                "totalMessages": 2
            },
            "createdAt": "2025-07-26T10:30:00.000Z",
            "updatedAt": "2025-07-26T10:30:15.000Z"
        }
    }
}
```

---

### Get Chat History

**GET** `/api/chats/:id/history`

**Query Parameters (optional):**

* `limit=<number>` — Number of recent messages to retrieve (defaults to 20).

**Behavior:**

* Returns formatted conversation history suitable for AI API calls.
* Only returns the most recent messages up to the specified limit.
* Only the chat owner can access their chat history.

**Headers:**

```
Authorization: Bearer <FIREBASE_ID_TOKEN>
```

**Response Format:**

```json
{
  "success": true,
  "message": "Chat history fetched successfully",
  "data": {
    "history": [ /* Array of formatted messages for AI API */ ],
    "chatId": "60f1b2c3d4e5f6a7b8c9d0e1",
    "title": "Chat title"
  }
}
```

<br>

Sample response:

```json
{
    "success": true,
    "message": "Chat history fetched successfully",
    "data": {
        "history": [
            {
                "role": "user",
                "content": "Can you recommend some sci-fi books?"
            },
            {
                "role": "assistant",
                "content": "I'd be happy to recommend some excellent sci-fi books! Here are a few classics and modern favorites..."
            }
        ],
        "chatId": "60f1b2c3d4e5f6a7b8c9d0e1",
        "title": "Can you recommend some sci-fi books?"
    }
}
```

---

### Create New Chat

**POST** `/api/chats`

**Input:** `req.body.data`

```json
{
  "title": "Book Recommendations", // optional, defaults to "New Chat"
  "context": "Discussion about sci-fi books", // optional
  "model": "gemini-pro" // optional, defaults to "gemini-pro"
}
```

**Behavior:**

* Creates a new chat session for the authenticated user.
* Chat starts with empty messages array.
* Title will be auto-generated from the first user message if not provided or left as "New Chat".

**Headers:**

```
Authorization: Bearer <FIREBASE_ID_TOKEN>
Content-Type: application/json
```

**Response Format:**

```json
{
  "success": true,
  "message": "Chat created successfully",
  "data": {
    "chat": { /* Newly created chat object */ }
  }
}
```

<br>

Sample request:

```json
{
    "data": {
        "title": "Book Recommendations",
        "context": "Looking for sci-fi book suggestions",
        "model": "gemini-pro"
    }
}
```

Sample response:

```json
{
    "success": true,
    "message": "Chat created successfully",
    "data": {
        "chat": {
            "_id": "60f1b2c3d4e5f6a7b8c9d0e1",
            "user": {
                "_id": "6843292c5cc2e9ee0b9bc0a9",
                "username": "bookworm",
                "displayName": "BookWorm",
                "avatar": "https://lh3.googleusercontent.com/..."
            },
            "title": "Book Recommendations",
            "context": "Looking for sci-fi book suggestions",
            "model": "gemini-pro",
            "messages": [],
            "isActive": true,
            "metadata": {
                "totalTokens": 0,
                "totalMessages": 0
            },
            "createdAt": "2025-07-26T10:30:00.000Z",
            "updatedAt": "2025-07-26T10:30:00.000Z"
        }
    }
}
```

---

### Add Message to Chat

**POST** `/api/chats/:id/messages`

**Input:** `req.body.data`

```json
{
  "role": "user", // required: "user" or "assistant"
  "content": "Can you recommend some sci-fi books?" // required: message content
}
```

**Behavior:**

* Adds a new message to an existing chat.
* Only the chat owner can add messages to their chat.
* Automatically updates the chat's metadata (total message count).
* If the chat title is still "New Chat" and this is the first user message, the title will be auto-generated.

**Headers:**

```
Authorization: Bearer <FIREBASE_ID_TOKEN>
Content-Type: application/json
```

**Response Format:**

```json
{
  "success": true,
  "message": "Message added successfully",
  "data": {
    "chat": { /* Updated chat object with new message */ }
  }
}
```

<br>

Sample request:

```json
{
    "data": {
        "role": "user",
        "content": "Can you recommend some sci-fi books?"
    }
}
```

Sample response:

```json
{
    "success": true,
    "message": "Message added successfully",
    "data": {
        "chat": {
            "_id": "60f1b2c3d4e5f6a7b8c9d0e1",
            "user": {
                "_id": "6843292c5cc2e9ee0b9bc0a9",
                "username": "bookworm",
                "displayName": "BookWorm",
                "avatar": "https://lh3.googleusercontent.com/..."
            },
            "title": "Can you recommend some sci-fi books?",
            "context": "Looking for sci-fi book suggestions",
            "model": "gemini-pro",
            "messages": [
                {
                    "_id": "60f1b2c3d4e5f6a7b8c9d0e2",
                    "role": "user",
                    "content": "Can you recommend some sci-fi books?",
                    "timestamp": "2025-07-26T10:30:00.000Z"
                }
            ],
            "isActive": true,
            "metadata": {
                "totalTokens": 0,
                "totalMessages": 1
            },
            "createdAt": "2025-07-26T10:30:00.000Z",
            "updatedAt": "2025-07-26T10:30:00.000Z"
        }
    }
}
```

---

### Update Chat

**PATCH** `/api/chats/:id`

**Input:** `req.body.data`
Any one or multiple of the following fields can be updated:

```json
{
  "title": "Updated Chat Title",
  "context": "Updated context about the chat",
  "model": "gemini-pro-vision"
}
```

**Behavior:**

* Only the **owner** can update their chat.
* Fields like `title`, `context`, and `model` can be updated.
* Messages cannot be updated through this endpoint (use the add message endpoint).

**Headers:**

```
Authorization: Bearer <FIREBASE_ID_TOKEN>
Content-Type: application/json
```

**Response Format:**

```json
{
  "success": true,
  "message": "Chat updated successfully",
  "data": {
    "chat": { /* Updated chat object */ }
  }
}
```

<br>

Sample request:

```json
{
    "data": {
        "title": "Science Fiction Book Discussion",
        "context": "Comprehensive discussion about sci-fi literature"
    }
}
```

Sample response:

```json
{
    "success": true,
    "message": "Chat updated successfully",
    "data": {
        "chat": {
            "_id": "60f1b2c3d4e5f6a7b8c9d0e1",
            "user": {
                "_id": "6843292c5cc2e9ee0b9bc0a9",
                "username": "bookworm",
                "displayName": "BookWorm",
                "avatar": "https://lh3.googleusercontent.com/..."
            },
            "title": "Science Fiction Book Discussion",
            "context": "Comprehensive discussion about sci-fi literature",
            "model": "gemini-pro",
            "messages": [
                {
                    "_id": "60f1b2c3d4e5f6a7b8c9d0e2",
                    "role": "user",
                    "content": "Can you recommend some sci-fi books?",
                    "timestamp": "2025-07-26T10:30:00.000Z"
                }
            ],
            "isActive": true,
            "metadata": {
                "totalTokens": 0,
                "totalMessages": 1
            },
            "createdAt": "2025-07-26T10:30:00.000Z",
            "updatedAt": "2025-07-26T11:00:00.000Z"
        }
    }
}
```

---

### Delete Chat

**DELETE** `/api/chats/:id`

**Behavior:**

* Only the **owner** can delete their chat.
* Performs a soft delete by setting `isActive` to `false`.
* Chat data is preserved but will not appear in chat lists.

**Headers:**

```
Authorization: Bearer <FIREBASE_ID_TOKEN>
```

**Response Format:**

```json
{
  "success": true,
  "message": "Chat deleted successfully"
}
```

<br>

Sample response:

```json
{
    "success": true,
    "message": "Chat deleted successfully",
    "data": {}
}
```

---