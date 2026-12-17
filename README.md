<div align="center">

# ⭐ ReviewReach

**Turn happy customers into Google reviews in under 30 seconds.**

AI-powered review drafting for local businesses. One QR code per branch, no app install for customers.

![React Native](https://img.shields.io/badge/React_Native-0.86-61DAFB?style=flat-square&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-SDK_57-000020?style=flat-square&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth_%26_Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Gemini](https://img.shields.io/badge/Gemini-AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Languages](https://img.shields.io/badge/Languages-25-blue?style=flat-square)

</div>

---

## 💡 The Problem

Local businesses live and die by Google reviews, but most happy customers never leave one. Writing a review takes effort, and customers don't know what to say.

## ✅ The Solution

ReviewReach removes the friction:

1. **Merchant** signs in, picks their branch from Google Maps, and gets a QR code and shareable link.
2. **Customer** scans the QR (or opens the link), rates their experience, and gets an AI-drafted review. No download or sign-up needed.
3. **One tap** on "Copy & Open Google" copies the review and opens the Google Maps review page.
4. **Merchant** sees real-time analytics: scans, link visits, reviews copied and conversion rate.

## ✨ Features

| For merchants | For customers |
|---|---|
| Google Sign-In and multi-branch management | Zero install: works from a QR scan in any browser |
| Branch picker backed by Google Maps | Star rating, then an instant AI-written draft |
| Printable and shareable QR codes | Voice input, streamed live to Deepgram |
| Live stats: scans, visits, copies, conversion rate | Customer page in English and Hindi |
| Private feedback inbox | One-tap copy and jump to Google |
| 25-language app interface, OTA updates | |

## 🏗️ Architecture

```mermaid
flowchart LR
    M[Merchant app<br/>React Native + Expo] -->|Auth, CRUD| F[(Firebase<br/>Auth + Firestore)]
    C[Customer web page<br/>static HTML] -->|review, voice, analytics| S[Express API proxy]
    S --> G[Gemini]
    S --> D[Deepgram STT]
    S --> P[Google Places]
    S --> F
```

**Security first:** every external API call (Gemini, Deepgram, Places, Firestore) goes through the Express proxy, so **no API keys ship to the browser or the app bundle**.

## 🧰 Tech Stack

| Layer | Technology |
|-------|-----------|
| App framework | React Native 0.86 + Expo SDK 57 |
| Language | TypeScript 5.7 |
| Auth | Firebase Auth + native Google Sign-In |
| Database | Cloud Firestore |
| AI | Gemini API (via backend proxy) |
| Speech-to-text | Deepgram nova-3 (via backend) |
| Backend | Node.js + Express API proxy |
| Navigation | React Navigation 6 (native stack) |
| i18n | 25 languages, custom lightweight system |
| Delivery | EAS Build (APK/AAB) + EAS Update (OTA) |

## 🧠 Key Engineering Decisions

- **Customer flow on a static page, not in the app.** QR codes point to `web/index.html` (GitHub Pages), so customers install nothing.
- **Cached AI drafts.** Star drafts are generated per branch and language and cached on the server, so most customer page loads are served without an AI call.
- **Streaming voice.** The browser streams audio to the backend over a WebSocket, and the backend relays it to Deepgram and forwards transcripts back.
- **Backend API proxy.** An earlier version called Gemini, Places and Firestore straight from the browser with exposed keys. All calls now go through `server/`.
- **Firebase JS SDK, not `@react-native-firebase`.** A Metro config override fixes the dual-package CJS/ESM resolution issue in SDK 57 (`metro.config.js`).
- **Native Google Sign-In** for reliable auth in APK builds, with a dev-skip fallback in Expo Go.
- **Atomic analytics.** Counters (`totalScans`, `linkVisits`, `reviewsCopied`) are flat fields incremented with `FieldValue.increment()` (app) or REST `fieldTransforms` (server), so concurrent scans never overwrite each other.

## 📁 Project Structure

```
merchant-review-app/
├── App.tsx                 # Root: providers + navigator
├── config.ts               # Environment variables
├── navigation/             # Auth-gated merchant stack
├── screens/                # Dashboard, BranchDetail, StoreSelector, FeedbackInbox, Settings, ...
├── components/             # QRCodeCard, StarRating, LanguageSelector, StoreSelector
├── services/               # firebase, aiService, analytics, mapsResolver
├── store/                  # MerchantContext: global auth + branch state
├── i18n/ · locales/        # 25 translations
├── web/index.html          # Customer-facing review page
├── firestore.rules         # Firestore security rules
└── server/                 # Express API proxy
    └── src/
        ├── routes/         # session, review (drafts + generate), voiceStream, places, placesSearch, buttons, events, analytics, feedback
        └── services/       # gemini, places, firestore, firebaseAdmin
```

## 🚀 Getting Started

### Prerequisites
- Node.js >= 20.19, plus Expo CLI and EAS CLI
- A Firebase project with Auth (Google provider) and Firestore enabled
- Google Cloud: Maps API key and OAuth client IDs (Web + Android)

### 1. Install
```bash
git clone https://github.com/Abhaysardhara/merchant-review-app.git
cd merchant-review-app
npm install --legacy-peer-deps
```

### 2. Configure the app
Create `.env`:
```env
EXPO_PUBLIC_GOOGLE_MAPS_API_KEY=your_maps_api_key
EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID=your_web_client_id
EXPO_PUBLIC_GOOGLE_ANDROID_CLIENT_ID=your_android_client_id
```
Add an Android app (`com.reviewreach.app`) in Firebase with your EAS SHA-1, then place `google-services.json` in the project root.

### 3. Run the backend
```bash
cd server && npm install
cp .env.example .env     # add your keys
npm run dev              # hot reload  |  npm run start for production
```

| Variable | Required | Purpose |
|----------|----------|---------|
| `DEEPGRAM_API_KEY` | Yes | Voice-to-text |
| `GEMINI_API_KEY` | Yes | AI review generation |
| `GOOGLE_MAPS_API_KEY` | Yes | Places API (New) |
| `FIREBASE_PROJECT_ID` | No | Defaults to the project's ID |
| `PORT` | No | Defaults to `3000` |

### 4. Run the app
```bash
npx expo start                                          # development (Expo Go uses dev-skip auth)
npx eas-cli build --platform android --profile preview  # APK
npx eas-cli build --platform android --profile production  # AAB
CI=1 npx eas-cli update --branch main --message "msg" --environment production  # OTA update
```

## 🌐 Deploying the Backend

After deploying `server/` (Cloud Run, Railway, Render, ...), update the domain in these places:

1. **`web/index.html`**: the `API_BASE` constant near the top of the script.
2. **`web/index.html`**: the `connect-src` directive of the Content-Security-Policy meta tag.
3. **`server/src/index.ts`**: restrict CORS, e.g. `app.use(cors({ origin: 'https://yourdomain.github.io' }))` (it allows all origins by default).

## 🌍 App Languages

The merchant app interface supports 25 languages. The customer review page currently supports English and Hindi.

English, Spanish, Hindi, Gujarati, Arabic, Bengali, Chinese, French, German, Indonesian, Italian, Japanese, Kannada, Korean, Malayalam, Marathi, Odia, Panjabi, Portuguese, Russian, Tamil, Telugu, Thai, Turkish, Urdu

## 👤 Author

**Abhay Sardhara**: [LinkedIn](https://www.linkedin.com/in/abhaysardhara7675/) · [GitHub](https://github.com/Abhaysardhara)

## 📄 License

Private. All rights reserved.
