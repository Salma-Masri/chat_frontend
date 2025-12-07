# Backend Implementation Checklist

## ✅ What to Build

### Database
- [x] `messages` table exists with correct columns
  - [x] id
  - [x] sender_id
  - [x] receiver_id
  - [x] content
  - [x] created_at
  - [x] updated_at
- [ ] `users` table exists with:
  - [ ] id
  - [ ] name
  - [ ] email
- [ ] (Optional) Add `read` boolean to messages table

---

### Endpoint 1: GET /api/chats
**Purpose:** Get list of all conversations

**Requirements:**
- [ ] Accepts Bearer token in Authorization header
- [ ] Extracts user ID from token
- [ ] Finds all users who have chatted with current user
- [ ] For each user, gets their last message
- [ ] Counts unread messages (optional if no `read` field)
- [ ] Returns array sorted by newest message first

**Response Format:**
```json
[
  {
    "user_id": "2",
    "user_name": "John Doe",
    "last_message": {
      "id": "123",
      "sender_id": "2",
      "receiver_id": "1",
      "content": "Hello!",
      "created_at": "2024-01-01T10:00:00Z",
      "updated_at": "2024-01-01T10:00:00Z"
    },
    "unread_count": 3
  }
]
```

**Test with Postman:**
```
GET http://localhost:3000/api/chats
Authorization: Bearer YOUR_TOKEN
```

---

### Endpoint 2: GET /api/messages
**Purpose:** Get all messages with a specific user

**Requirements:**
- [ ] Accepts Bearer token in Authorization header
- [ ] Accepts `user_id` query parameter
- [ ] Extracts current user ID from token
- [ ] Returns all messages between current user and specified user
- [ ] Sorts by created_at ascending (oldest first)

**Response Format:**
```json
[
  {
    "id": "1",
    "sender_id": "1",
    "receiver_id": "2",
    "content": "Hi!",
    "created_at": "2024-01-01T09:00:00Z",
    "updated_at": "2024-01-01T09:00:00Z"
  }
]
```

**Test with Postman:**
```
GET http://localhost:3000/api/messages?user_id=2
Authorization: Bearer YOUR_TOKEN
```

---

### Endpoint 3: POST /api/messages
**Purpose:** Send a new message

**Requirements:**
- [ ] Accepts Bearer token in Authorization header
- [ ] Extracts sender_id from token (NOT from request body!)
- [ ] Accepts receiver_id and content from request body
- [ ] Creates new message in database
- [ ] Sets created_at and updated_at to current time
- [ ] Returns the created message

**Request Format:**
```json
{
  "receiver_id": "2",
  "content": "Hello!"
}
```

**Response Format:**
```json
{
  "id": "124",
  "sender_id": "1",
  "receiver_id": "2",
  "content": "Hello!",
  "created_at": "2024-01-01T10:05:00Z",
  "updated_at": "2024-01-01T10:05:00Z"
}
```

**Test with Postman:**
```
POST http://localhost:3000/api/messages
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json

{
  "receiver_id": "2",
  "content": "Test message"
}
```

---

## 🔐 Authentication

- [ ] All endpoints require Bearer token
- [ ] Token is validated on every request
- [ ] User ID is extracted from token
- [ ] Invalid token returns 401 Unauthorized
- [ ] Missing token returns 401 Unauthorized

---

## 📝 Data Format Requirements

### Timestamps
- [ ] Use ISO 8601 format: `2024-01-01T10:00:00Z`
- [ ] Include timezone (Z for UTC)
- [ ] Both created_at and updated_at required

### IDs
- [ ] Can be strings or numbers (Flutter converts to string)
- [ ] Must be unique
- [ ] Must be consistent across requests

### User Names
- [ ] Must be included in chat list response
- [ ] Should come from users table
- [ ] Handle missing names gracefully (return "Unknown User")

---

## 🧪 Testing Steps

### 1. Test Authentication
- [ ] Request without token returns 401
- [ ] Request with invalid token returns 401
- [ ] Request with valid token succeeds

### 2. Test GET /api/chats
- [ ] Returns empty array if no chats
- [ ] Returns correct user names
- [ ] Returns last message for each user
- [ ] Sorts by newest message first
- [ ] Unread count is correct (or 0 if not implemented)

### 3. Test GET /api/messages
- [ ] Returns empty array if no messages
- [ ] Returns all messages between two users
- [ ] Includes messages in both directions
- [ ] Sorts by oldest first
- [ ] Doesn't return messages from other users

### 4. Test POST /api/messages
- [ ] Creates message in database
- [ ] Sets sender_id from token (not request)
- [ ] Sets created_at and updated_at
- [ ] Returns created message with ID
- [ ] Validates required fields (receiver_id, content)
- [ ] Returns 400 if validation fails

---

## 🐛 Error Handling

### Required Error Responses

**401 Unauthorized:**
```json
{
  "message": "Invalid or missing authentication token"
}
```

**400 Bad Request:**
```json
{
  "message": "Missing required field: receiver_id"
}
```

**404 Not Found:**
```json
{
  "message": "User not found"
}
```

**500 Internal Server Error:**
```json
{
  "message": "Internal server error"
}
```

---

## 📊 SQL Query Examples

### Get Chats (Simplified)
```sql
SELECT DISTINCT
  CASE 
    WHEN m.sender_id = :current_user_id THEN m.receiver_id
    ELSE m.sender_id
  END as user_id,
  u.name as user_name,
  m.* as last_message,
  0 as unread_count
FROM messages m
JOIN users u ON u.id = user_id
WHERE m.sender_id = :current_user_id 
   OR m.receiver_id = :current_user_id
ORDER BY m.created_at DESC
```

### Get Messages
```sql
SELECT * FROM messages
WHERE (sender_id = :current_user_id AND receiver_id = :other_user_id)
   OR (sender_id = :other_user_id AND receiver_id = :current_user_id)
ORDER BY created_at ASC
```

### Create Message
```sql
INSERT INTO messages (sender_id, receiver_id, content, created_at, updated_at)
VALUES (:sender_id, :receiver_id, :content, NOW(), NOW())
RETURNING *
```

---

## 🚀 Deployment Checklist

- [ ] All endpoints implemented
- [ ] All endpoints tested with Postman
- [ ] Authentication working
- [ ] Database migrations run
- [ ] Environment variables configured
- [ ] CORS enabled for Flutter app
- [ ] Error handling implemented
- [ ] Logging configured
- [ ] API documentation created
- [ ] Frontend team notified

---

## 📞 Communication with Frontend

### Share with Frontend Team:
1. [ ] API base URL (e.g., `http://192.168.1.100:3000/api`)
2. [ ] How to get authentication token
3. [ ] Sample token for testing
4. [ ] Any deviations from this spec
5. [ ] When endpoints are ready for testing

### Ask Frontend Team:
1. [ ] Do they need any additional fields?
2. [ ] Is the response format correct?
3. [ ] Do they need pagination?
4. [ ] Do they need any optional endpoints?

---

## 🎯 Priority Order

### Must Have (MVP):
1. ✅ Database table structure
2. ⏳ Authentication system
3. ⏳ GET /api/chats
4. ⏳ GET /api/messages
5. ⏳ POST /api/messages

### Nice to Have:
6. ⏳ Read/unread status
7. ⏳ PUT /api/messages/:id/read
8. ⏳ Message editing
9. ⏳ Message deletion
10. ⏳ Pagination

### Future:
11. ⏳ WebSockets for real-time
12. ⏳ Push notifications
13. ⏳ File uploads
14. ⏳ Group chats

---

## ✅ Definition of Done

An endpoint is "done" when:
- [ ] Code is written and committed
- [ ] Works in Postman with valid token
- [ ] Returns correct response format
- [ ] Handles errors properly
- [ ] Returns appropriate status codes
- [ ] Frontend team has tested it
- [ ] No known bugs

---

## 📝 Notes

- Frontend is ready and waiting for these endpoints
- Frontend can test with mock data while you build
- Frontend has detailed documentation in `API_INTEGRATION_GUIDE.md`
- Frontend will switch to real API by changing one line of code
- Any questions? Check `BACKEND_REQUIREMENTS.md` or ask frontend team
