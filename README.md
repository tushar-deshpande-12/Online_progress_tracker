# Udemy Course Progress Tracker

A comprehensive system for tracking your Udemy course progress with automatic syncing and smart analytics.

## System Architecture

### Components

1. **Browser Extension** (Chrome/Edge)
   - Captures course progress from Udemy pages
   - Syncs data to backend API
   - Shows quick progress overview in popup

2. **Backend API** (Node.js + Express)
   - RESTful API for data management
   - SQLite database for course storage
   - Authentication system for multi-user support

3. **Mobile App** (React Native)
   - Cross-platform (iOS/Android)
   - Real-time progress tracking
   - Daily goals and analytics
   - Push notifications for reminders

## Features

- ✅ Automatic progress syncing from Udemy
- ✅ Course completion tracking
- ✅ Daily lecture goals calculation
- ✅ Time estimation for course completion
- ✅ Progress visualization with charts
- ✅ Offline support in mobile app
- ✅ Multi-device sync

## Project Structure

```
udemy-tracker/
├── browser-extension/    # Chrome extension
├── backend/             # Node.js API server
├── mobile-app/          # React Native app
└── shared/             # Shared types and utilities
```

## Getting Started

See individual README files in each component directory for setup instructions.
