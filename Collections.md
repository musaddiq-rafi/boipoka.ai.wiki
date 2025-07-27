## Collection Routes

### List Collections

**GET** `/api/collections`

**Query Parameters (optional):**

* `owner=me` — Fetch collections belonging to the current authenticated user.
* `owner=<uid>` — Fetch public collections of the specified user.
* `search=<query>` — Search collections by title (case insensitive).

**Behavior:**

* Responses are paginated, 20 per page
* No `owner` param → Return all **public** collections (sorted by most recent).
* `owner=me` → Return **all** collections of the authenticated user (private + public).
* `owner=<uid>` → Return **public** collections of the specified user.
* `search=<query>` → Search collections by title (case insensitive). Can be combined with `owner` parameter.

**Response Format:**

```json
{
  "success": true,
  "message": "Collections fetched successfully",
  "data": {
    "collections": [ /* Array of collection objects */ ]
  }
}
```
<br>

Sample response:
```json
{
    "success": true,
    "message": "Collections fetched successfully",
    "data": {
        "collections": [
            {
                "_id": "683f1f3c250888a671a2cfe3",
                "user": {
                    "_id": "683f1f1c250888a671a2cfe0",
                    "username": "raiyan",
                    "displayName": "Raiyan",
                    "avatar": "https://lh3.googleusercontent.com/a/ACg8ocLbn..."
                },
                "title": "Best Horror stories",
                "description": "So scary you'll pee your pants",
                "books": [],
                "tags": [],
                "visibility": "public",
                "createdAt": "2025-06-03T16:13:48.542Z",
                "updatedAt": "2025-06-03T16:13:48.542Z",
                "__v": 0
            }
        ]
    }
}
```


---

### Create a Collection

**POST** `/api/collections`

**Input:** `req.body.data`

```json
{
  "title": "My Book List",
  "description": "Books I love to recommend",
  "books": [
    { "volumeId": "google-book-id-1" },
    { "volumeId": "google-book-id-2" }
  ],
  "visibility": "private" // optional, defaults to "public"
}
```

**Behavior:**

* Authenticated user creates a collection.
* Empty `books` array is allowed.

**Response Format:**

```json
{
  "success": true,
  "message": "Collection created successfully",
  "data": {
    "collection": { /* Newly created collection object */ }
  }
}
```

<br>

Sample response:

```json
{
    "success": true,
    "message": "Collection created successfully",
    "data": {
        "collection": {
            "user": {
                "_id": "683f1f1c250888a671a2cfe0",
                "username": "raiyan",
                "displayName": "Raiyan",
                "avatar": "https://lh3.googleusercontent.com/a/ACg8ocLbn7..."
            },
            "title": "Best Horror stories",
            "description": "So scary you'll pee your pants",
            "books": [],
            "tags": [],
            "visibility": "public",
            "_id": "683f1f3c250888a671a2cfe3",
            "createdAt": "2025-06-03T16:13:48.542Z",
            "updatedAt": "2025-06-03T16:13:48.542Z",
            "__v": 0
        }
    }
}
```

---

### Get a Collection by ID

**GET** `/api/collections/:id`

**Behavior:**

* Return the collection if:

  * It is **public**, OR
  * It belongs to the **authenticated user**

**Response Format:**

```json
{
  "success": true,
  "message": "Collection fetched successfully",
  "data": {
    "collection": { /* Collection details */ }
  }
}
```

<br>

Sample response:

```json
{
    "success": true,
    "message": "Collection fetched successfully",
    "data": {
        "collection": {
            "_id": "683f1f3c250888a671a2cfe3",
            "user": {
                "_id": "683f1f1c250888a671a2cfe0",
                "username": "raiyan",
                "displayName": "Raiyan",
                "avatar": "https://lh3.googleusercontent.com/a/ACg8ocLbn7..."
            },
            "title": "Best Horror stories",
            "description": "So scary you'll pee your pants",
            "books": [
                {
                    "volumeId": "7NRDAQAAMAAJ",
                    "_id": "683f3fb0cf197e63478c4ee7",
                    "addedAt": "2025-06-03T18:32:16.304Z"
                }
            ],
            "tags": [],
            "visibility": "public",
            "createdAt": "2025-06-03T16:13:48.542Z",
            "updatedAt": "2025-06-03T18:32:16.305Z",
            "__v": 3
        }
    }
}
```

---

### Update a Collection

**PATCH** `/api/collections/:id`

**Input:** `req.body.data`

```json
{
  "title": "Updated Title",
  "description": "Updated description",
  "visibility": "friends",
  "addBook": "google-book-id-3",
  "removeBook": "google-book-id-1"
}
```

**Behavior:**

* Only the **owner** can update.
* You can:

  * Change `title`, `description`, `visibility`
  * Add a book using `addBook` **(collection limit: 100 books maximum)**
  * Remove a book using `removeBook`

**Response Format:**

```json
{
  "success": true,
  "message": "Collection updated successfully",
  "data": {
    "collection": { /* Updated collection */ }
  }
}
```

<br>
<br>

Adding a book to collection for example, `req.body.data`:
```json
{
    "data": {
        "addBook": "7NRDAQAAMAAJ"
    }
}
```

Sample response:

```json
{
    "success": true,
    "message": "Collection updated successfully",
    "data": {
        "collection": {
            "_id": "683f1f3c250888a671a2cfe3",
            "user": {
                "_id": "683f1f1c250888a671a2cfe0",
                "username": "raiyan",
                "displayName": "Raiyan",
                "avatar": "https://lh3.googleusercontent.com/a/ACg8ocLbn7..."
            },
            "title": "Best Horror stories",
            "description": "So scary you'll pee your pants",
            "books": [
                {
                    "volumeId": "7NRDAQAAMAAJ",
                    "_id": "683f3dd2cf197e63478c4ece",
                    "addedAt": "2025-06-03T18:24:18.189Z"
                }
            ],
            "tags": [],
            "visibility": "public",
            "createdAt": "2025-06-03T16:13:48.542Z",
            "updatedAt": "2025-06-03T18:24:18.194Z",
            "__v": 1
        }
    }
}
```

---

### Delete a Collection

**DELETE** `/api/collections/:id`

**Behavior:**

* Only the **owner** can delete their collection.

**Response:**

```json
{
  "success": true,
  "message": "Collection deleted successfully",
  "data": {
    "collection": { /* All collection of current user after deletion*/ }
  }
}
```
