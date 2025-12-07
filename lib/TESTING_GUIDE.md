# Testing Guide

## How to Test Receiving Messages

### Current Setup
The app already has received messages in the mock data. When you open a chat, you'll see:
- **Your messages** (purple bubbles on the right)
- **Received messages** (gray bubbles on the left)

### Test Receiving New Messages

#### Option 1: Use the Test Button (Mock Mode Only)
1. Make sure `useMockData = true` in `lib/util/app_config.dart`
2. Run the app
3. Open any chat
4. Look for the **comment icon** (💬) in the top right
5. Click it to simulate receiving a random message
6. The message will appear on the left side (gray bubble)

#### Option 2: Check Existing Messages
1. Run the app with mock data
2. Open the chat with **Sarah** - you'll see received messages
3. Open the chat with **Mike Chen** - you'll see received messages
4. Open the chat with **Emma Wilson** - you'll see received messages

### Mock Data Explanation

The mock service has these conversations:

**Chat with Sarah (User ID: 2)**
- Sarah: "Hi there!" (received)
- You: "Hello! How can I help you?"
- Sarah: "Hey! How are you doing?" (received)

**Chat with Mike Chen (User ID: 3)**
- Mike: "Are we still meeting tomorrow?" (received)
- You: "Yes, at 3 PM!"
- Mike: "See you tomorrow!" (received)

**Chat with Emma Wilson (User ID: 4)**
- Emma: "Thanks for your help 😊" (received)

### How Messages Are Identified

In the code:
```dart
// Received message
senderId: '2',  // From Sarah
receiverId: '1',  // To you

// Sent message
senderId: '1',  // From you
receiverId: '2',  // To Sarah
```

The app checks `message.isMine(currentUserId)` to determine:
- **true** = Your message (purple, right side)
- **false** = Received message (gray, left side)

### Testing with Real Backend

When you connect to the real backend:

1. Backend sends messages where `receiver_id` = your user ID
2. App automatically shows them on the left (gray bubbles)
3. Your messages (where `sender_id` = your user ID) show on the right (purple bubbles)

### Real-time Testing (Future)

For real-time message receiving, backend needs to implement:
- **WebSockets** or **Server-Sent Events**
- **Push notifications**
- **Polling** (check for new messages every few seconds)

Currently, you need to:
1. Refresh the chat (go back and open again)
2. Or pull to refresh (if implemented)
3. Or use the test button in mock mode

## Summary

✅ **Received messages already work** - they show on the left in gray bubbles  
✅ **Test button available** - click the comment icon to simulate receiving  
✅ **Mock data has examples** - open any chat to see received messages  
⏳ **Real-time updates** - needs backend WebSocket implementation
