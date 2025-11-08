# Setup Instructions

## Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Chrome or Edge browser
- React Native development environment set up for iOS/Android

## 1. Backend Setup

Navigate to the backend directory:
```bash
cd backend
npm install
npm start
```

The API server will run on `http://localhost:3000`

## 2. Browser Extension Setup

### For Development:
1. Open Chrome/Edge browser
2. Go to `chrome://extensions/` or `edge://extensions/`
3. Enable "Developer mode"
4. Click "Load unpacked"
5. Select the `browser-extension` folder
6. The extension icon should appear in your toolbar

### For Production:
1. Update the API URL in `content.js` and `popup.js` to your production server
2. Create extension icons (16x16, 32x32, 48x48, 128x128 PNG files)
3. Package the extension for Chrome Web Store / Edge Add-ons

## 3. Mobile App Setup

### React Native Setup:

```bash
cd mobile-app
npm install
```

### iOS Setup:
```bash
cd ios
pod install
cd ..
npm run ios
```

### Android Setup:
```bash
npm run android
```

### Configuration:
1. Update `API_URL` in `App.js` to your backend server address
2. For production, replace `localhost` with your server's IP or domain

## 4. Usage

### Browser Extension:
1. Navigate to any Udemy course page
2. The extension automatically detects and syncs progress
3. Click the extension icon to see quick stats
4. Use "Sync Now" to manually sync progress

### Mobile App:
1. Open the app
2. View all your synced courses in the Dashboard
3. Check Analytics for detailed progress stats
4. Configure goals and reminders in Settings

## 5. Features

### Automatic Features:
- ✅ Progress syncs when you complete lectures
- ✅ Tracks time spent on courses
- ✅ Calculates daily goals based on target completion date
- ✅ Shows estimated completion time

### Manual Features:
- 📱 View progress across all devices
- 📊 Analyze learning patterns
- 🎯 Set custom completion targets
- 🔔 Daily study reminders

## 6. Troubleshooting

### Extension not working:
- Ensure you're on a Udemy course page (`udemy.com/course/*/learn/*`)
- Check browser console for errors
- Verify backend server is running

### Mobile app not syncing:
- Check API_URL configuration
- Ensure backend server is accessible from your device
- For local development, use your computer's IP address, not localhost

### Database issues:
- Delete `udemy_tracker.db` and restart the backend to recreate tables
- Check SQLite is properly installed

## 7. Development Tips

### Testing the extension:
- Use Chrome DevTools to inspect the popup
- Check the Console in DevTools for the current tab to see content script logs
- Use Network tab to monitor API calls

### Backend API endpoints:
- `GET /api/health` - Health check
- `POST /api/courses/sync` - Sync course data
- `GET /api/courses` - Get all courses
- `GET /api/courses/:id` - Get specific course
- `GET /api/stats` - Get learning statistics
- `POST /api/goals` - Update goals

### Mobile app debugging:
- Use React Native Debugger
- Enable remote debugging in the app
- Use `console.log` for debugging
- Check Metro bundler output for errors

## 8. Security Considerations

For production:
1. Implement proper authentication (JWT tokens)
2. Use HTTPS for API communication
3. Add rate limiting to API endpoints
4. Validate and sanitize all inputs
5. Use environment variables for sensitive data
6. Implement CORS properly

## 9. Future Enhancements

Potential features to add:
- 📈 Advanced analytics with charts
- 👥 Social features (compare with friends)
- 🏆 Gamification (badges, streaks)
- 📝 Note-taking within the app
- 🔄 Sync with Udemy's API (if available)
- 📅 Calendar integration
- 💬 Study groups and discussions
- 🎯 AI-powered learning recommendations
