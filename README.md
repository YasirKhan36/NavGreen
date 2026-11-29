# NavGreen

> [!NOTE]
> **This is a fork.** The original, [Armaan-Dip-Singh-Maan/HackTheChange](https://github.com/Armaan-Dip-Singh-Maan/HackTheChange), is our team's [Hack the Change 2025](https://hack-the-change-2025.devpost.com/) submission, so it stays as submitted. This copy only changes the README and stops tracking `node_modules`. The code is the same.

NavGreen helps drivers reduce their carbon footprint by choosing lower-emission routes. It compares the driving routes between two places, estimates the CO₂ each one saves for your vehicle, and ranks drivers on a leaderboard by lifetime CO₂ saved.

## Features

- **Route comparison:** enter a destination, starting from your current location or an address you type. Mapbox returns the alternative driving routes, drawn on the map with the distance, time and CO₂ saved for each. Tap a route to select it.
- **CO₂ estimate:** a per-kilometre emission factor for gas, diesel, hybrid or EV, scaled by vehicle category (sedan, SUV or pickup truck) and average speed. Savings are measured against the highest-emission route, or for a hybrid or EV, against the same route in a gas car.
- **Profile:** set your vehicle category and engine type, and see your points (3 per kg of CO₂ saved), your progress toward 500 points, and your lifetime CO₂ saved.
- **Leaderboard:** the top 50 users by lifetime CO₂ saved.
- **Accounts:** email and password sign-up and login.

Choosing a route doesn't add its savings to your lifetime total yet, so points and the leaderboard show the total stored in Firestore.

## Built with

Expo SDK 54 with Expo Router · React Native · TypeScript · Mapbox Directions and Geocoding · Firebase Authentication and Firestore

## Getting started

You need Node.js, the Expo Go app on your phone, a Firebase project with Authentication and Firestore, and a Mapbox access token.

1. Clone the repository and install dependencies:

   ```sh
   git clone https://github.com/YasirKhan36/NavGreen.git
   cd NavGreen/app-version1
   npm install
   ```

2. Create a `.env` file in `app-version1/` with your keys:

   ```sh
   EXPO_MAPBOX_PUBLIC_TOKEN=your_mapbox_token
   EXPO_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
   EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
   EXPO_PUBLIC_FIREBASE_PROJECT_ID=your_firebase_project_id
   EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
   EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
   EXPO_PUBLIC_FIREBASE_APP_ID=your_firebase_app_id
   ```

3. Start the app and scan the QR code with Expo Go:

   ```sh
   npx expo start
   ```

## Project structure

```
app-version1/
├── app/            Expo Router screens: login, signup, home, leaderboard, profile
├── components/     Map and routes (MapRoute.tsx), CO₂ estimates (emissions.tsx), shared UI
├── firebase/       Firebase app, Auth and Firestore setup
├── constants/      Theme
└── hooks/          Color scheme helpers
```

## Team

- Eknoor Singh - Full-stack developer
- Luqman Ajani - Frontend developer
- Yasir - Product developer & Full-stack developer
- Armaan - AI/ML intern & freelancer
