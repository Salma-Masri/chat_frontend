# Read Status Guide - Tick Icons

## How It Works

### Single Tick (✓)
- **Gray color**
- Means: Message sent but not read yet
- Shows when you send a message and the other person hasn't opened the chat

### Double Tick (✓✓)
- **Blue color**
- Means: Message sent and read
- Shows when the other person has opened the chat and seen your message

## Where You See It

The ticks appear in the **chat list** (main page), next to the last message preview, but **only if you sent the last message**.

```
┌─────────────────────────────────────┐
│  S  Sarah                    10:30  │
│  ✓  Hello! how can I help?         │  ← Single tick (not read)
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│  J  Judy                      9:15  │
│  ✓✓ ok, no problem                 │  ← Double tick (read)
└─────────────────────────────────────┘
```

## Testing

### 1. Send a Message
- Open any chat
- Send a message
- Go back to chat list
- You'll see a **single gray tick** (✓) next to your message

### 2. Simulate Reading
- The other person "reads" it when they open the chat
- In mock mode, messages are automatically marked as read when you open a chat
- The tick changes to **double blue ticks** (✓✓)

### 3. Check Different Chats
Look at the chat list:
- **Sarah**: Last message from her → No ticks (she sent it)
- **Judy**: Last message from you, not read → Single gray tick (✓)
- **Fadi**: Last message from him → No ticks (he sent it)

## Backend Requirements

For this to work with real backend, you need:

### 1. Add `is_read` Field to Messages Table
```sql
ALTER TABLE messages ADD COLUMN is_read BOOLEAN DEFAULT FALSE;
```

### 2. Mark Messages as Read
When user opens a chat, mark all messages as read:
```sql
UPDATE messages 
SET is_read = TRUE 
WHERE receiver_id = :current_user_id 
  AND sender_id = :other_user_id 
  AND is_read = FALSE;
```

### 3. Return Read Status in API
```json
{
  "id": "123",
  "sender_id": "1",
  "receiver_id": "2",
  "content": "Hello",
  "created_at": "2024-01-01T10:00:00Z",
  "is_read": true
}
```

### 4. Chat List Should Include Read Status
```json
{
  "user_id": "2",
  "user_name": "Sarah",
  "last_message": {
    "id": "123",
    "sender_id": "1",
    "receiver_id": "2",
    "content": "Hello",
    "is_read": true
  }
}
```

## Summary

✅ **Single tick (✓)** = Sent, not read (gray)  
✅ **Double tick (✓✓)** = Sent and read (blue)  
✅ **No ticks** = Last message was from the other person  
✅ **Works in mock mode** = Test it now!  
⏳ **Backend needs** = Add `is_read` field to database
