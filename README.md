<div align="center">

# 🗺️ AI Travel Planner

**An AI-powered travel planning app built with React Native & Expo**

<br />

![React Native](https://img.shields.io/badge/-React_Native-black?style=for-the-badge&logoColor=white&logo=react&color=61DAFB)
![Expo](https://img.shields.io/badge/-Expo-black?style=for-the-badge&logoColor=white&logo=expo&color=000020)
![TypeScript](https://img.shields.io/badge/-TypeScript-black?style=for-the-badge&logoColor=white&logo=typescript&color=3178C6)
![Firebase](https://img.shields.io/badge/-Firebase-black?style=for-the-badge&logoColor=white&logo=firebase&color=FFCA28)
![Gemini](https://img.shields.io/badge/-Gemini_AI-black?style=for-the-badge&logoColor=white&logo=google&color=4285F4)
![Google Places](https://img.shields.io/badge/-Google_Places_API-black?style=for-the-badge&logoColor=white&logo=googlemaps&color=34A853)

</div>

---

## Overview

AI Travel Planner is a cross-platform mobile app that generates personalized travel itineraries using Google's Gemini AI. Tell the app where you want to go, how many days, who you're traveling with, and your budget — and it builds a full trip plan including flights, hotels, and a day-by-day itinerary.

---

## Features

- **AI Trip Generation** — Powered by Gemini 1.5 Flash; generates complete travel plans with flights, hotels, and daily activities
- **Smart Place Search** — Google Places Autocomplete to find any destination worldwide
- **Step-by-step Trip Wizard** — Select traveler type, travel dates (up to 5 days), and budget level
- **Trip Management** — All trips saved to Firebase Firestore, accessible any time
- **Firebase Auth** — Secure email/password sign-up and login
- **Trip Details View** — Flights with booking links, hotel ratings and prices, full daily itinerary
- **Cross-Platform** — Runs on iOS and Android via Expo Go

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React Native + Expo SDK 54 |
| Navigation | Expo Router (file-based routing) |
| AI | Google Gemini 1.5 Flash (`@google/generative-ai`) |
| Auth & Database | Firebase (Auth + Firestore) |
| Location | Google Places Autocomplete API |
| Photos | Google Maps Static / Places Photo API |
| Fonts | Expo Font (Outfit family) |
| State | React Context API |

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18+
- [Expo Go](https://expo.dev/go) app on your iOS or Android device
- API keys (see below)

### Required API Keys

| Key | Where to get it |
|---|---|
| `EXPO_PUBLIC_API_KEY` | Firebase Console → Project Settings → Web API Key |
| `EXPO_PUBLIC_GOOGLE_GEMINI_API_KEY` | [Google AI Studio](https://aistudio.google.com/app/apikey) |
| `EXPO_PUBLIC_GOOGLE_MAP_API_KEY` | Google Cloud Console → APIs & Services → Credentials (enable Places API + Maps Static API) |

### Installation

1. **Clone the repo**
   ```bash
   git clone https://github.com/jnaneshshetty51/ai-travel-planner-app.git
   cd ai-travel-planner-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create a `.env` file** in the project root
   ```env
   EXPO_PUBLIC_API_KEY=your_firebase_api_key
   EXPO_PUBLIC_GOOGLE_GEMINI_API_KEY=your_gemini_api_key
   EXPO_PUBLIC_GOOGLE_MAP_API_KEY=your_google_maps_api_key
   ```

4. **Start the development server**
   ```bash
   npm start
   ```

5. **Open on your device** — Scan the QR code in the terminal with the Expo Go app

---

## Project Structure

```
ai-travel-planner-app/
├── app/                        # Screens & routing (Expo Router)
│   ├── _layout.jsx             # Root layout with context + fonts
│   ├── index.tsx               # Auth check / entry point
│   ├── (tabs)/                 # Bottom tab navigation
│   │   ├── MyTrip.jsx          # User's saved trips
│   │   ├── Discover.jsx        # Discover screen
│   │   └── Profile.jsx         # Profile screen
│   ├── auth/                   # Authentication screens
│   │   ├── sign-in/
│   │   └── sign-up/
│   ├── create-trip/            # Trip creation wizard (5 steps)
│   │   ├── Search-Place.jsx    # Step 1: Destination search
│   │   ├── Select-Traveler.jsx # Step 2: Traveler type
│   │   ├── Select-Dates.jsx    # Step 3: Travel dates
│   │   ├── Select-Budget.jsx   # Step 4: Budget selection
│   │   ├── Review-Trip.jsx     # Step 5: Review before generate
│   │   └── Generate-Trip.jsx   # AI generation + loading screen
│   └── trip-details/           # Full trip view
├── components/                 # Reusable UI components
│   ├── CreateTrip/
│   ├── MyTrips/
│   └── TripDetails/
├── config/                     # Firebase + Gemini AI setup
│   ├── FirebaseConfig.js
│   └── AiModel.js
├── constants/                  # Colors, traveler options, etc.
├── context/                    # CreateTripContext (global trip state)
└── assets/                     # Images, fonts
```

---

## User Flow

```
Login / Sign Up
      ↓
  My Trips tab
      ↓
 Start New Trip
      ↓
  Search Place  →  Select Traveler  →  Select Dates  →  Select Budget  →  Review  →  Generate
                                                                                         ↓
                                                                               AI builds itinerary
                                                                                         ↓
                                                                              Saved to Firestore
                                                                                         ↓
                                                                              View Trip Details
```

---

## Environment Notes

- `.env` is gitignored — never commit your API keys
- The Gemini API key is accessed via `process.env.EXPO_PUBLIC_GOOGLE_GEMINI_API_KEY`
- Firebase and Google Maps keys are loaded via `react-native-dotenv` using the `@env` module alias

---

## License

MIT
