# API Integration Guide

## Overview
This guide explains how to integrate your Flutter chat app with the backend API and how to test with mock data.

---

## 🔄 Switching Between Mock and Real API

### Using Mock Data (Testing Without Backend)
1. Open `util/app_config.dart`
2. Set `useMockData = true`
3. Run the app - it will use fake data from `MockChatService`

### Using Real API (When Backend is Ready)
1. Open `util/app_config.dart`
2. Set `useMockData = false`
3. Update `apiBaseUrl` with your backend URL
4. Run the app - it will connect to your real backend

```dart
// util/app_config.dart
class AppConfig {
  static const bool useMockData = false; // Change to false for real API
  static const String apiBaseUrl = 'http://192.168.1.100:3000/api'; // Your backend URL
}
```

---

## 📋 Backend Requirements

### Database Table Structure ✅
Your backend already has the correct table structure:

```sql
messages
├── id (primary key)
├── sender_id (foreign key to users)
├── receiver_id (foreign key to users)
├── content (text)
├── created_at (timestamp)
└── updated_at (timestamp)
```

### Required API Endpoints

#### 1. GET /api/chats
**Purpose:** Get list of all conversations for the current user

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

**Backend Logic:**
- Get current user ID from authentication token
- Find all unique users who have exchanged messages with current user
- For each user, get their last message
- Count unread messages (where receiver_id = current_user_id)
- Return sorted by last message time (newest first)

**SQL Example:**
```sql
SELECT 
  u.id as user_id,
  u.name as user_name,
  m.* as last_message,
  (SELECT COUNT(*) FROM messages 
   WHERE sender_id = u.id 
   AND receiver_id = :current_user_id 
   AND read = false) as unread_count
FROM users u
JOIN messages m ON (m.sender_id = u.id OR m.receiver_id = u.id)
WHERE (m.sender_id = :current_user_id OR m.receiver_id = :current_user_id)
  AND u.id != :current_user_id
GROUP BY u.id
ORDER BY m.created_at DESC
```

---

#### 2. GET /api/messages?user_id={userId}
**Purpose:** Get all messages between current user and specified user

**Response Format:**
```json
[
  {
    "id": "1",
    "sender_id": "1",
    "receiver_id": "2",
    "content": "Hi there!",
    "created_at": "2024-01-01T09:00:00Z",
    "updated_at": "2024-01-01T09:00:00Z"
  },
  {
    "id": "2",
    "sender_id": "2",
    "receiver_id": "1",
    "content": "Hello!",
    "created_at": "2024-01-01T09:05:00Z",
    "updated_at": "2024-01-01T09:05:00Z"
  }
]
```

**Backend Logic:**
- Get current user ID from authentication token
- Get user_id from query parameter
- Return all messages where:
  - (sender_id = current_user AND receiver_id = user_id) OR
  - (sender_id = user_id AND receiver_id = current_user)
- Sort by created_at (oldest first)

**SQL Example:**
```sql
SELECT * FROM messages
WHERE (sender_id = :current_user_id AND receiver_id = :other_user_id)
   OR (sender_id = :other_user_id AND receiver_id = :current_user_id)
ORDER BY created_at ASC
```

---

#### 3. POST /api/messages
**Purpose:** Send a new message

**Request Body:**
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

**Backend Logic:**
- Get current user ID from authentication token (this becomes sender_id)
- Get receiver_id and content from request body
- Create new message in database
- Set created_at and updated_at to current timestamp
- Return the created message

**Important:** Backend should automatically set sender_id from the authenticated user's token, NOT from the request body (for security).

---

#### 4. PUT /api/messages/{messageId}/read (OPTIONAL)
**Purpose:** Mark a specific message as read

**Note:** This requires adding a `read` boolean field to your messages table.

**Request:** Empty body
**Response:** Success message

---

#### 5. PUT /api/chats/{userId}/read (OPTIONAL)
**Purpose:** Mark all messages from a user as read

**Request:** Empty body
**Response:** Success message

---

## 🔐 Authentication

### Current Implementation
The app expects a Bearer token for authentication:

```dart
// In util/api.dart
headers['Authorization'] = 'Bearer $authToken';
```

### What Backend Needs to Do:
1. Validate the Bearer token in every request
2. Extract user ID from the token
3. Use this user ID as the current user for all operations

### Setting the Token in Flutter:
```dart
// After user logs in, save the token
Api.authToken = 'your_token_here';

// You can also save it permanently using shared_preferences
```

---

## 🧪 Testing with Postman

### 1. Test GET /api/chats
```
GET http://localhost:3000/api/chats
Headers:
  Authorization: Bearer YOUR_TOKEN_HERE
```

### 2. Test GET /api/messages
```
GET http://localhost:3000/api/messages?user_id=2
Headers:
  Authorization: Bearer YOUR_TOKEN_HERE
```

### 3. Test POST /api/messages
```
POST http://localhost:3000/api/messages
Headers:
  Authorization: Bearer YOUR_TOKEN_HERE
  Content-Type: application/json
Body:
{
  "receiver_id": "2",
  "content": "Hello from Postman!"
}
```

---

## 📱 Testing the Flutter App

### Option 1: Use Mock Data (Recommended for Development)
1. Set `useMockData = true` in `util/app_config.dart`
2. Run the app
3. All data comes from `MockChatService` - no backend needed
4. You can modify mock data in `util/mock_chat_service.dart`

### Option 2: Use Real API
1. Make sure backend is running
2. Set `useMockData = false` in `util/app_config.dart`
3. Update `apiBaseUrl` with your backend URL:
   - Local: `http://localhost:3000/api`
   - Network: `http://192.168.1.100:3000/api` (use your computer's IP)
4. Set authentication token: `Api.authToken = 'your_token'`
5. Run the app

---

## 🐛 Troubleshooting

### "Failed to load chats" Error
- Check if backend is running
- Verify `apiBaseUrl` is correct
- Check if authentication token is set
- Look at backend logs for errors
- Try with mock data first to isolate the issue

### "Network error" Message
- Check if you can access backend URL from browser
- If using Android emulator, use `http://10.0.2.2:3000` instead of `localhost`
- If using iOS simulator, `localhost` should work
- If using physical device, use your computer's IP address

### Messages Not Sending
- Check POST /api/messages endpoint in Postman first
- Verify request body format matches backend expectations
- Check backend logs for validation errors

---

## 📝 Additional Backend Recommendations

### 1. Add a "read" Field (Optional but Recommended)
```sql
ALTER TABLE messages ADD COLUMN read BOOLEAN DEFAULT FALSE;
```

This allows tracking which messages have been read for the unread count feature.

### 2. Add User Names
The app needs user names for the chat list. Backend should:
- Have a `users` table with `id` and `name` fields
- Join with users table when returning chat list
- Return `user_name` in the response

### 3. Add Pagination (For Large Chat Histories)
```
GET /api/messages?user_id=2&page=1&limit=50
```

### 4. Add Real-time Updates (Optional)
Consider using WebSockets or Server-Sent Events for real-time message delivery:
- When a new message arrives, push it to the recipient
- Update chat list in real-time

---

## 🚀 Next Steps

1. ✅ Test with mock data to verify UI works
2. ✅ Share this document with backend team
3. ⏳ Backend implements the required endpoints
4. ⏳ Test endpoints with Postman
5. ⏳ Switch to real API in Flutter app
6. ⏳ Test end-to-end functionality
7. ⏳ Add authentication flow
8. ⏳ Deploy to production

---

## 📞 Questions for Backend Team

If you have questions, ask your backend team:

1. What is the exact URL for the API? (e.g., `http://192.168.1.100:3000/api`)
2. How do I get an authentication token for testing?
3. Do you have a users table with user names?
4. Can you implement the endpoints listed in this document?
5. What is the expected date format for timestamps? (ISO 8601 recommended)

---

## 📄 File Structure

```
lib/
├── models/
│   ├── chat.dart          # Chat model with fromJson
│   └── message.dart       # Message model with fromJson/toJson
├── util/
│   ├── api.dart           # HTTP client with auth
│   ├── chat_service.dart  # Real API service
│   ├── mock_chat_service.dart  # Mock data service
│   └── app_config.dart    # Toggle between mock/real
└── pages/
    ├── chats_page.dart    # Chat list (uses service)
    └── chat_detail_page.dart  # Chat messages (uses service)
```

---

## ✅ Summary

- **Mock data is ready** - You can test the app without backend
- **API structure is documented** - Backend knows what to build
- **Easy switching** - Change one line to switch between mock and real API
- **Error handling** - App shows clear errors if API fails
- **Comments everywhere** - Code is well-documented for your team
