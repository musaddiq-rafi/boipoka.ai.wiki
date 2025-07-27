## Reading List Routes

### Get Current User's Reading List

**GET** `/api/reading-list/me`

**Behavior:**

* Returns all reading list items of the **authenticated user**.

**Response Format:**

```json
{
  "success": true,
  "message": "Reading list fetched successfully",
  "data": {
    "readingList": [ /* Array of reading list items */ ]
  }
}
```

<br>
Sample response

```json
{
    "success": true,
    "message": "Reading list for current user fetched successfully",
    "data": {
        "readingList": [
            {
                "_id": "684ee3a724bd0e1c029018e9",
                "user": "6843292c5cc2e9ee0b9bc0a9",
                "volumeId": "book-id-1",
                "status": "interested",
                "visibility": "public",
                "createdAt": "2025-06-15T15:15:51.999Z",
                "updatedAt": "2025-06-15T15:15:51.999Z",
                "__v": 0
            },
            {
                "_id": "684ee3e524bd0e1c029018f0",
                "user": "6843292c5cc2e9ee0b9bc0a9",
                "volumeId": "book-id-2",
                "status": "reading",
                "startedAt": "2025-06-10T00:00:00.000Z",
                "visibility": "public",
                "createdAt": "2025-06-15T15:16:53.399Z",
                "updatedAt": "2025-06-15T15:16:53.399Z",
                "__v": 0
            }
        ]
    }
}
```

---

### Get Public Reading List of a User

**GET** `/api/reading-list/:userID`

**Behavior:**

* Returns only the **public** reading list items of the specified user.
* If no public items exist, returns an empty array.

**Response Format:**

```json
{
  "success": true,
  "message": "Reading list fetched successfully",
  "data": {
    "readingList": [ /* Array of public reading list items */ ]
  }
}
```

---

### Add Book to Reading List

**POST** `/api/reading-list`

**Input:** `req.body.data`

```json
{
  "volumeId": "google-book-id-1",
  "status": "interested",
  "startedAt": "2025-06-01T00:00:00.000Z", // optional depending on status
  "completedAt": "2025-06-05T00:00:00.000Z", // optional depending on status
  "visibility": "private" // optional, defaults to "public"
}
```

**Behavior:**

* Adds a new item to the current user's reading list.
* Ensures proper validation for `startedAt` and `completedAt` based on `status`.

**Date Validation Rules:**

| status       | startedAt | completedAt | Rule                                                                 |
|--------------|-----------|-------------|----------------------------------------------------------------------|
| interested   | ❌        | ❌          | No dates needed                                                     |
| reading      | ✅        | ❌          | `startedAt` required, `completedAt` **must not be present**         |
| completed    | ✅        | ✅          | Both dates required. `completedAt` must not be earlier than `startedAt` |

**Response Format:**

```json
{
  "success": true,
  "message": "Book added to reading list successfully",
  "data": {
    "readingList": [ /* Full updated reading list of the user */ ]
  }
}
```

<br>

Sample request:
```json
{
    "data": {
        "volumeId": "book-id-2",
        "status": "reading",
        "startedAt": "2025-06-10T00:00:00.000Z"
    }
}
```


Sample Response:
```json
{
    "success": true,
    "message": "Book added to reading list successfully",
    "data": {
        "readingList": [
            {
                "_id": "684ee3a724bd0e1c029018e9",
                "user": "6843292c5cc2e9ee0b9bc0a9",
                "volumeId": "book-id-1",
                "status": "interested",
                "visibility": "public",
                "createdAt": "2025-06-15T15:15:51.999Z",
                "updatedAt": "2025-06-15T15:15:51.999Z",
                "__v": 0
            },
            {
                "_id": "684ee3e524bd0e1c029018f0",
                "user": "6843292c5cc2e9ee0b9bc0a9",
                "volumeId": "book-id-2",
                "status": "reading",
                "startedAt": "2025-06-10T00:00:00.000Z",
                "visibility": "public",
                "createdAt": "2025-06-15T15:16:53.399Z",
                "updatedAt": "2025-06-15T15:16:53.399Z",
                "__v": 0
            }
        ]
    }
}
```


---

### Update Reading List Item

**PATCH** `/api/reading-list/:id`

**Input:** `req.body.data`

```json
{
  "status": "completed",
  "startedAt": "2025-06-01T00:00:00.000Z",
  "completedAt": "2025-06-05T00:00:00.000Z",
  "visibility": "friends"
}
```

**Behavior:**

* Only the **owner** can update their own reading list items.
* Updates the item by merging existing values with incoming ones.
* Enforces validation based on status:

**Date Validation Rules:**

| status       | startedAt | completedAt | Rule                                                                 |
|--------------|-----------|-------------|----------------------------------------------------------------------|
| interested   | ❌        | ❌          | No dates needed                                                     |
| reading      | ✅        | ❌          | `startedAt` required, `completedAt` **must not be present**         |
| completed    | ✅        | ✅          | Both dates required. `completedAt` must not be earlier than `startedAt` |

**Response Format:**

```json
{
  "success": true,
  "message": "Reading list updated successfully",
  "data": {
    "readingList": [ /* Full updated reading list of the user */ ]
  }
}
```
<br>

Sample request:
PATCH `/api/reading-list/684ee3e524bd0e1c029018f0`
```json
{
    "data": {
        "status": "completed",
        "startedAt": "2025-06-10T00:00:00.000Z",
        "completedAt": "2025-06-15T00:00:00.000Z"
    }
}
```

Sample response:
```json
{
    "success": true,
    "message": "Reading list updated successfully",
    "data": {
        "readingList": [
            {
                "_id": "684ee3a724bd0e1c029018e9",
                "user": "6843292c5cc2e9ee0b9bc0a9",
                "volumeId": "book-id-1",
                "status": "interested",
                "visibility": "public",
                "createdAt": "2025-06-15T15:15:51.999Z",
                "updatedAt": "2025-06-15T15:15:51.999Z",
                "__v": 0
            },
            {
                "_id": "684ee3e524bd0e1c029018f0",
                "user": "6843292c5cc2e9ee0b9bc0a9",
                "volumeId": "book-id-2",
                "status": "completed",
                "startedAt": "2025-06-10T00:00:00.000Z",
                "visibility": "public",
                "createdAt": "2025-06-15T15:16:53.399Z",
                "updatedAt": "2025-06-15T15:50:56.680Z",
                "__v": 0,
                "completedAt": "2025-06-15T00:00:00.000Z"
            },
            {
                "_id": "684eeaa43154dfec142df8a5",
                "user": "6843292c5cc2e9ee0b9bc0a9",
                "volumeId": "book-id-3",
                "status": "completed",
                "startedAt": "2025-06-10T00:00:00.000Z",
                "completedAt": "2025-06-15T00:00:00.000Z",
                "visibility": "public",
                "createdAt": "2025-06-15T15:45:40.891Z",
                "updatedAt": "2025-06-15T15:45:40.891Z",
                "__v": 0
            }
        ]
    }
}
```


---

### Delete from Reading List

**DELETE** `/api/reading-list/:id`

**Behavior:**

* Only the **owner** can delete a reading list item.

**Response Format:**

```json
{
  "success": true,
  "message": "Reading list item deleted successfully",
  "data": {
    "readingList": [ /* Full updated reading list of the user */ ]
  }
}
```

<br>

Sample Response:
```json
{
    "success": true,
    "message": "Reading list item deleted successfully",
    "data": {
        "readingList": [
            {
                "_id": "684ee3a724bd0e1c029018e9",
                "user": "6843292c5cc2e9ee0b9bc0a9",
                "volumeId": "book-id-1",
                "status": "interested",
                "visibility": "public",
                "createdAt": "2025-06-15T15:15:51.999Z",
                "updatedAt": "2025-06-15T15:15:51.999Z",
                "__v": 0
            },
            {
                "_id": "684ee3e524bd0e1c029018f0",
                "user": "6843292c5cc2e9ee0b9bc0a9",
                "volumeId": "book-id-2",
                "status": "reading",
                "startedAt": "2025-06-10T00:00:00.000Z",
                "visibility": "public",
                "createdAt": "2025-06-15T15:16:53.399Z",
                "updatedAt": "2025-06-15T15:16:53.399Z",
                "__v": 0
            }
        ]
    }
}
```