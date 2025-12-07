# Message Types - Visual Guide

## How Messages Look

### Your Messages (Sent)
```
                                    ┌─────────────────┐
                                    │ Hello!          │ ← Purple
                                    │ 10:30           │
                                    └─────────────────┘
                                              ↑
                                         Right side
```

### Received Messages
```
┌─────────────────┐
│ Hi there!       │ ← Gray
│ 10:25           │
└─────────────────┘
        ↑
   Left side
```

## In the Code

### Sent Message
```dart
Message(
  id: '1',
  senderId: '1',      // Your ID
  receiverId: '2',    // Other person's ID
  content: 'Hello!',
  createdAt: DateTime.now(),
)
```
**Result:** Purple bubble on the right

### Received Message
```dart
Message(
  id: '2',
  senderId: '2',      // Other person's ID
  receiverId: '1',    // Your ID
  content: 'Hi there!',
  createdAt: DateTime.now(),
)
```
**Result:** Gray bubble on the left

## How to Test

### 1. Open the App
```bash
flutter run
```

### 2. Open Any Chat
- Click on "Sarah"
- You'll see both types of messages

### 3. Send a Message
- Type something
- Click send
- Your message appears on the right (purple)

### 4. Simulate Receiving (Test Button)
- Click the comment icon (💬) in top right
- A message appears on the left (gray)

## Current User ID

The app uses `currentUserId = '1'` (you)

So:
- `senderId: '1'` = Your message
- `receiverId: '1'` = Message to you (received)

## Backend Integration

When connected to real backend:

### Sending
```
You send: "Hello"
    ↓
POST /api/messages
{
  "receiver_id": "2",
  "content": "Hello"
}
    ↓
Backend saves with sender_id from your token
    ↓
Returns message with sender_id = your ID
    ↓
App shows on right (purple)
```

### Receiving
```
Other user sends message
    ↓
Backend saves with:
  sender_id = their ID
  receiver_id = your ID
    ↓
You fetch messages
    ↓
GET /api/messages?user_id=2
    ↓
Backend returns all messages
    ↓
App checks each message:
  - If sender_id = your ID → right (purple)
  - If receiver_id = your ID → left (gray)
```

## Summary

✅ **Received messages** = Gray bubbles on left  
✅ **Sent messages** = Purple bubbles on right  
✅ **Test button** = Simulate receiving (mock mode)  
✅ **Already working** = Open any chat to see examples
