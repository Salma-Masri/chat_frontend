# Simple Guide

## What Changed

1. **Search bar now has a clear button** - Click X to go back to all chats
2. **Code is simpler** - Removed arrow functions, made everything clearer
3. **API class is simple** - Just like your original, easy to understand

## How to Use

### Test Now (Mock Data)
```bash
flutter run
```

### Switch to Real Backend
Edit `lib/util/app_config.dart`:
```dart
static const bool useMockData = false;
static const String apiBaseUrl = 'http://YOUR_IP:3000/api';
```

## Backend Needs 3 Endpoints

### 1. GET /api/chats
Returns list of conversations

### 2. GET /api/messages?user_id=2
Returns messages with user 2

### 3. POST /api/messages
Send new message
Body: `{"receiver_id": "2", "content": "Hello"}`

## Files You Need to Know

- `lib/util/app_config.dart` - Switch between mock and real API
- `lib/util/api.dart` - Simple HTTP client
- `lib/util/chat_service.dart` - Real API calls
- `lib/util/mock_chat_service.dart` - Fake data for testing

## That's It!

Everything else is in the other documentation files if you need details.
