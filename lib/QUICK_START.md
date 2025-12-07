# Quick Start Guide

## 🚀 How to Run the App Right Now

### Step 1: Use Mock Data (No Backend Needed!)
The app is already configured to use mock data, so you can test it immediately:

```bash
flutter run
```

That's it! The app will work with fake data.

---

## 🔄 How to Switch to Real Backend (When Ready)

### Step 1: Open Configuration File
Open `lib/util/app_config.dart`

### Step 2: Change Two Lines
```dart
class AppConfig {
  // Change this from true to false
  static const bool useMockData = false;
  
  // Change this to your backend URL
  static const String apiBaseUrl = 'http://192.168.1.100:3000/api';
}
```

### Step 3: Run the App
```bash
flutter run
```

---

## 📱 Finding Your Backend URL

### If Backend is on Your Computer:
- **Android Emulator:** `http://10.0.2.2:3000/api`
- **iOS Simulator:** `http://localhost:3000/api`
- **Physical Device:** `http://YOUR_COMPUTER_IP:3000/api`

### To Find Your Computer's IP:
- **Windows:** Open CMD and type `ipconfig`
- **Mac/Linux:** Open Terminal and type `ifconfig`
- Look for IPv4 address (e.g., 192.168.1.100)

---

## ✅ What's Already Done

✅ Models match your backend table structure  
✅ API service with authentication  
✅ Mock service for testing without backend  
✅ Error handling and loading states  
✅ Comments explaining everything  
✅ Easy toggle between mock and real API  

---

## 📋 What Backend Needs to Do

Share `BACKEND_REQUIREMENTS.md` with your backend team. They need to create 3 endpoints:

1. `GET /api/chats` - List of conversations
2. `GET /api/messages?user_id={id}` - Messages with a user
3. `POST /api/messages` - Send a message

Full details in `API_INTEGRATION_GUIDE.md`

---

## 🧪 Testing

### Test with Mock Data (Now):
1. Keep `useMockData = true`
2. Run app
3. Everything works with fake data
4. Modify fake data in `lib/util/mock_chat_service.dart` if needed

### Test with Real Backend (Later):
1. Make sure backend is running
2. Set `useMockData = false`
3. Update `apiBaseUrl`
4. Run app
5. If errors occur, check:
   - Is backend running?
   - Is URL correct?
   - Can you access it in browser?
   - Check backend logs

---

## 🐛 Common Issues

### "Failed to load chats"
- Backend is not running
- Wrong URL in `apiBaseUrl`
- Backend endpoints not implemented yet
- **Solution:** Switch back to mock data while backend is being built

### "Network error"
- Can't reach backend
- Wrong IP address
- Firewall blocking connection
- **Solution:** Test backend URL in browser first

### App crashes
- Check Flutter console for error messages
- Run `flutter doctor` to check setup
- Make sure all dependencies are installed: `flutter pub get`

---

## 📞 Need Help?

1. Check `API_INTEGRATION_GUIDE.md` for detailed documentation
2. Check `BACKEND_REQUIREMENTS.md` for backend specs
3. Look at code comments - everything is explained
4. Ask your backend team about their API status

---

## 🎯 Current Status

- ✅ **Frontend:** Ready to use with mock data
- ✅ **Models:** Match backend table structure
- ✅ **API Integration:** Ready to connect
- ⏳ **Backend:** Waiting for endpoints to be implemented
- ⏳ **Testing:** Can test with mock data now, real API later

---

## 📁 Important Files

- `lib/util/app_config.dart` - **Toggle mock/real API here**
- `lib/util/mock_chat_service.dart` - Mock data for testing
- `lib/util/chat_service.dart` - Real API calls
- `API_INTEGRATION_GUIDE.md` - Full documentation
- `BACKEND_REQUIREMENTS.md` - What backend needs to build
