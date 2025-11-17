# TeleChat - React Video Chat App

A peer-to-peer video chat application built with React, PeerJS, and Firebase.

## 🚀 Quick Start

The app works in **Demo Mode** out of the box! Just deploy to Vercel and:
1. Share your generated ID with friends
2. Enter their ID to start video calls
3. For chat functionality, follow the Firebase setup below

## ✨ Features

- **Video & Audio Calls**: Works immediately with PeerJS
- **Text Chat**: Requires Firebase setup
- **Self-Test Mode**: Test your camera/mic
- **Responsive Design**: Works on desktop and mobile

## 🔧 Firebase Setup (Optional - for chat)

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project
3. Enable Firestore Database
4. Get your config from Project Settings > General > Web App
5. Replace the `defaultFirebaseConfig` in `index.html` with your config:

```javascript
const defaultFirebaseConfig = {
    apiKey: "your-actual-api-key",
    authDomain: "your-project.firebaseapp.com",
    projectId: "your-actual-project-id", 
    storageBucket: "your-project.appspot.com",
    messagingSenderId: "your-sender-id",
    appId: "your-app-id"
};
```

## 🌐 Deploy to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/yourusername/telechat)

Or manually:
1. Push code to GitHub
2. Connect to Vercel
3. Deploy!

## 📱 How to Use

1. **Get your ID**: Your unique ID appears in the header
2. **Share with friends**: Send your ID to people you want to call
3. **Connect**: Enter their ID in the input field
4. **Call**: Click "Video" or "Call" to start
5. **Chat**: Type messages (requires Firebase setup)

## 🛠️ Technical Stack

- **Frontend**: React 18 (via CDN)
- **Styling**: Tailwind CSS
- **WebRTC**: PeerJS for peer-to-peer connections
- **Database**: Firebase Firestore (optional)
- **Deployment**: Vercel

## 🔒 Privacy

- Video calls are peer-to-peer (no server involved)
- Chat messages stored in your Firebase (you control the data)
- No personal information required

## 🐛 Troubleshooting

- **White screen**: Check browser console for errors
- **Can't connect**: Check if both users have internet and allow camera/mic permissions
- **Chat not working**: Set up Firebase configuration
- **Video not showing**: Allow camera permissions in browser