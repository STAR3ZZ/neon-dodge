# NEON DODGE — Firebase setup

The game runs completely without Firebase. Local profiles, XP, crystals, skins, missions and scores stay in the player's browser until a Firebase Web app is configured.

## 1. Create a Firebase Web app

1. Open the Firebase project in the Firebase Console.
2. Go to Project settings → General → Your apps → Add app → Web.
3. Copy the Web app configuration object.
4. Open `firebase-config.js` in this repository and replace `null` with that object:

```js
window.NEON_DODGE_FIREBASE_CONFIG = {
  apiKey: "YOUR_WEB_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.firebasestorage.app",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

The Firebase Web config is intended to be present in client-side code. Do not put service-account keys, Admin SDK credentials, or other private keys here.

## 2. Enable anonymous sign-in

Firebase Console → Authentication → Sign-in method → enable **Anonymous**.

## 3. Create Firestore

Firebase Console → Firestore Database → Create database.

Publish the rules from `firestore.rules` in Firestore → Rules. These rules allow public reads for the leaderboard but only allow an authenticated client to create its own score records. Scores cannot be edited or deleted by clients.

## 4. Publish and test

Commit `firebase-config.js` with the project config and publish the site. The game loads Firebase only when a valid config exists. The leaderboard screen will then show cloud status and a Top 10 section. Without config, the game continues to use local scores.

## Current cloud scope

- Anonymous Firebase Authentication for a browser/device identity.
- Firestore Top 10 score reads.
- New score submissions with nickname, score, mode, world and timestamp.
- XP, crystals, purchased characters and missions remain local in this release. Cross-device account sync and a recoverable player account require a persistent sign-in provider and a separate data model.
