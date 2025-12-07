# Architecture Overview

## 📊 How the App Works

```
┌─────────────────────────────────────────────────────────────┐
│                         Flutter App                          │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────┐         ┌──────────────┐                  │
│  │ ChatsPage    │         │ChatDetailPage│                  │
│  │              │         │              │                  │
│  │ - Shows list │         │ - Shows msgs │                  │
│  │   of chats   │────────▶│   with user  │                  │
│  │ - Search     │         │ - Send msgs  │                  │
│  └──────┬───────┘         └──────┬───────┘                  │
│         │                        │                           │
│         │                        │                           │
│         ▼                        ▼                           │
│  ┌─────────────────────────────────────┐                    │
│  │        AppConfig                     │                    │
│  │  useMockData = true/false ◀─────────┼─── Toggle Here!   │
│  └─────────────┬───────────────────────┘                    │
│                │                                             │
│       ┌────────┴────────┐                                    │
│       │                 │                                    │
│       ▼                 ▼                                    │
│  ┌─────────┐      ┌──────────┐                              │
│  │  Mock   │      │   Real   │                              │
│  │ Service │      │ Service  │                              │
│  │         │      │          │                              │
│  │ Fake    │      │ API      │                              │
│  │ Data    │      │ Calls    │                              │
│  └─────────┘      └────┬─────┘                              │
│                        │                                     │
└────────────────────────┼─────────────────────────────────────┘
                         │
                         │ HTTP Requests
                         │ (with Bearer token)
                         │
                         ▼
              ┌──────────────────┐
              │   Backend API    │
              ├──────────────────┤
              │                  │
              │ GET  /api/chats  │
              │ GET  /api/messages│
              │ POST /api/messages│
              │                  │
              └────────┬─────────┘
                       │
                       ▼
              ┌──────────────────┐
              │    Database      │
              ├──────────────────┤
              │                  │
              │  messages table  │
              │  - id            │
              │  - sender_id     │
              │  - receiver_id   │
              │  - content       │
              │  - created_at    │
              │  - updated_at    │
              │                  │
              └──────────────────┘
```

---

## 🔄 Data Flow

### Loading Chats
```
User opens app
    ↓
ChatsPage calls service.getChats()
    ↓
AppConfig checks: useMockData?
    ↓
┌───────────────┬───────────────┐
│ TRUE          │ FALSE         │
│ (Mock)        │ (Real)        │
↓               ↓               │
MockService     ChatService     │
returns fake    makes HTTP      │
data instantly  request         │
                ↓               │
                Backend API     │
                ↓               │
                Database        │
                ↓               │
                Returns data    │
└───────────────┴───────────────┘
    ↓
ChatsPage displays chats
```

### Sending Message
```
User types message and clicks send
    ↓
ChatDetailPage calls service.sendMessage()
    ↓
AppConfig checks: useMockData?
    ↓
┌───────────────┬───────────────┐
│ TRUE          │ FALSE         │
│ (Mock)        │ (Real)        │
↓               ↓               │
MockService     ChatService     │
adds to fake    makes POST      │
data array      request         │
                ↓               │
                Backend API     │
                ↓               │
                Saves to DB     │
                ↓               │
                Returns msg     │
└───────────────┴───────────────┘
    ↓
ChatDetailPage displays new message
```

---

## 📁 File Structure

```
lib/
├── models/
│   ├── chat.dart              # Chat model
│   │   - Represents a conversation
│   │   - Built from messages
│   │   - Has fromJson() for API
│   │
│   └── message.dart           # Message model
│       - Matches DB table
│       - Has fromJson() and toJson()
│
├── util/
│   ├── app_config.dart        # ⭐ TOGGLE HERE
│   │   - useMockData flag
│   │   - API base URL
│   │   - Current user ID
│   │
│   ├── api.dart               # HTTP client
│   │   - GET, POST, PUT, DELETE
│   │   - Adds auth token
│   │   - Handles errors
│   │
│   ├── chat_service.dart      # Real API service
│   │   - getChats()
│   │   - getMessages()
│   │   - sendMessage()
│   │
│   └── mock_chat_service.dart # Mock service
│       - Same methods as real service
│       - Returns fake data
│       - No network calls
│
├── pages/
│   ├── chats_page.dart        # Chat list screen
│   │   - Loads chats from service
│   │   - Search functionality
│   │   - Shows loading/error states
│   │
│   └── chat_detail_page.dart  # Chat screen
│       - Loads messages from service
│       - Sends messages via service
│       - Shows loading/error states
│
└── data/
    └── sample_data.dart       # Old sample data (not used anymore)
```

---

## 🎯 Key Design Decisions

### 1. Service Pattern
Both `ChatService` and `MockChatService` have the same methods:
- `getChats()`
- `getMessages(userId)`
- `sendMessage(receiverId, content)`

This means you can switch between them without changing any UI code!

### 2. Single Toggle Point
Everything is controlled by one flag in `app_config.dart`:
```dart
static const bool useMockData = true; // or false
```

### 3. Error Handling
Every API call is wrapped in try-catch:
- Shows loading spinner while fetching
- Shows error message if fails
- Has retry button
- Falls back gracefully

### 4. Comments Everywhere
Every file has detailed comments explaining:
- What each function does
- What backend should return
- How to use the code
- What to tell backend team

---

## 🔐 Authentication Flow

```
User logs in
    ↓
Backend returns token
    ↓
App saves token: Api.authToken = token
    ↓
Every API request includes:
Authorization: Bearer {token}
    ↓
Backend validates token
    ↓
Backend extracts user ID
    ↓
Backend uses user ID for queries
```

**Note:** Login screen not implemented yet. For now, you need to manually set the token.

---

## 🧪 Testing Strategy

### Phase 1: Mock Data (Now)
- Set `useMockData = true`
- Test all UI functionality
- No backend needed
- Fast development

### Phase 2: Backend Development (Parallel)
- Backend team builds endpoints
- Test with Postman
- Share test results

### Phase 3: Integration (Later)
- Set `useMockData = false`
- Connect to real backend
- Test end-to-end
- Fix any issues

### Phase 4: Production (Final)
- Deploy backend
- Update `apiBaseUrl` to production URL
- Release app

---

## 📊 Backend Table Structure

```sql
messages
├── id              (Primary Key)
├── sender_id       (Foreign Key → users.id)
├── receiver_id     (Foreign Key → users.id)
├── content         (Text)
├── created_at      (Timestamp)
└── updated_at      (Timestamp)

users (needed for names)
├── id              (Primary Key)
├── name            (String)
└── email           (String)
```

---

## 🚀 Deployment Checklist

- [ ] Backend implements 3 required endpoints
- [ ] Test endpoints with Postman
- [ ] Set `useMockData = false`
- [ ] Update `apiBaseUrl` to production URL
- [ ] Test app with real backend
- [ ] Implement login screen
- [ ] Save auth token securely
- [ ] Add token refresh logic
- [ ] Test on multiple devices
- [ ] Deploy backend
- [ ] Release app

---

## 💡 Future Enhancements

1. **Real-time messaging** - WebSockets for instant delivery
2. **Message status** - Sent, delivered, read indicators
3. **Media messages** - Images, videos, files
4. **Push notifications** - Alert when new message arrives
5. **Message editing** - Edit sent messages
6. **Message deletion** - Delete messages
7. **Typing indicators** - Show when other user is typing
8. **Online status** - Show who's online
9. **Message search** - Search within conversations
10. **Group chats** - Multiple users in one chat
