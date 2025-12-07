# Profile Images Guide

## What Changed

✅ **Removed read status** - No more tick icons  
✅ **Added profile images** - Like WhatsApp  
✅ **Total unread count** - Badge next to "Messages" in app bar

## Profile Images

### How It Works

The app now supports profile images with automatic fallback:

1. **If user has image URL** → Shows circular profile photo
2. **If no image** → Shows first letter of name (like before)

### Mock Data

The mock service uses free profile images from `pravatar.cc`:
- Sarah: Has profile image
- Judy: Has profile image  
- Fadi: Has profile image
- Layla: Has profile image

### Adding Your Own Images

#### Option 1: Network Images (URLs)
```dart
avatarUrl: 'https://example.com/profile.jpg'
```

#### Option 2: Local Assets
1. Add image to `assets/images/` folder
2. Update `pubspec.yaml`:
```yaml
flutter:
  assets:
    - assets/images/
```
3. Use in code:
```dart
avatarUrl: 'assets/images/profile.jpg'
```

#### Option 3: No Image (Letter Fallback)
```dart
avatarUrl: ''  // Empty string shows first letter
```

## Total Unread Count Badge

### Where to See It

Look at the app bar next to "Messages":
```
Messages  [3]  ← Badge shows total unread messages
```

The badge:
- Shows total unread count from all chats
- Purple background (kZeiti color)
- Only appears if there are unread messages
- Updates automatically when you read messages

### How It Calculates

```dart
int total = 0;
for (var chat in allChats) {
  total += chat.unreadCount;
}
```

## Backend Integration

### User Profile Images

Backend should return image URL in user data:

```json
{
  "user_id": "2",
  "user_name": "Sarah",
  "profile_image": "https://example.com/users/2/profile.jpg",
  "last_message": {...}
}
```

### Chat Model Update

```dart
Chat(
  id: userId,
  name: userName,
  avatarUrl: profileImage ?? '',  // Use image URL or empty string
  ...
)
```

### Image Storage Options

1. **Cloud Storage** (Recommended)
   - AWS S3
   - Google Cloud Storage
   - Cloudinary
   - Return full URL in API

2. **Backend Server**
   - Store in `/uploads/profiles/`
   - Return URL: `https://api.example.com/uploads/profiles/user123.jpg`

3. **Base64** (Not recommended for production)
   - Encode image as base64 string
   - Large payload size

## Testing

### Run the App
```bash
flutter run
```

### What You'll See

1. **Profile images** for Sarah, Judy, Fadi, Layla
2. **Total unread badge** next to "Messages" (if there are unread messages)
3. **No tick icons** in chat list

### Customize Mock Images

Edit `util/mock_chat_service.dart`:

```dart
final Map<String, String> _userImages = {
  '2': 'https://your-image-url.com/sarah.jpg',
  '3': 'assets/images/judy.jpg',
  '4': '',  // Will show 'F' letter
};
```

## Summary

✅ **Profile images work** - Shows circular photos  
✅ **Automatic fallback** - Shows letter if no image  
✅ **Total unread badge** - In app bar next to "Messages"  
✅ **No read status** - Removed tick icons  
✅ **Ready for backend** - Just return image URLs
