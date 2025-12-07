# Backend Requirements - Quick Reference

## 🎯 What Backend Team Needs to Implement

### 3 Required Endpoints

---

### 1️⃣ GET /api/chats
**Get list of conversations**

**Response:**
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

**Logic:**
- Get current user from auth token
- Find all users who have chatted with current user
- Return their last message and unread count
- Sort by newest message first

---

### 2️⃣ GET /api/messages?user_id={userId}
**Get messages with a specific user**

**Response:**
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

**Logic:**
- Get current user from auth token
- Return all messages between current user and specified user
- Sort by oldest first

---

### 3️⃣ POST /api/messages
**Send a new message**

**Request:**
```json
{
  "receiver_id": "2",
  "content": "Hello!"
}
```

**Response:**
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

**Logic:**
- Get sender_id from auth token (NOT from request body)
- Create message in database
- Return created message

---

## 🔐 Authentication

All endpoints require:
```
Authorization: Bearer {token}
```

Backend must:
1. Validate token
2. Extract user ID from token
3. Use this as current user ID

---

## 📊 Database

Your existing table is correct:
```sql
messages
├── id
├── sender_id
├── receiver_id
├── content
├── created_at
└── updated_at
```

**Recommended additions:**
1. Add `read` boolean field for unread count
2. Ensure you have a `users` table with `name` field

---

## 🧪 Test with Postman

```bash
# 1. Get chats
GET http://localhost:3000/api/chats
Authorization: Bearer YOUR_TOKEN

# 2. Get messages
GET http://localhost:3000/api/messages?user_id=2
Authorization: Bearer YOUR_TOKEN

# 3. Send message
POST http://localhost:3000/api/messages
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json

{
  "receiver_id": "2",
  "content": "Test message"
}
```

---

## ⚠️ Important Notes

1. **sender_id** must come from auth token, not request body (security!)
2. **Timestamps** should be ISO 8601 format: `2024-01-01T10:00:00Z`
3. **IDs** can be strings or numbers (Flutter converts to string)
4. **User names** are needed for chat list display

---

## 📞 Questions?

Contact frontend developer if you need:
- Clarification on any endpoint
- Different response format
- Additional fields
- Help with testing
