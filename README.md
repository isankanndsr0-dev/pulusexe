# PulseChat — Long-Distance Chat, Calls & Media Sharing for Android

A WhatsApp-style Android messaging app built with **Kotlin + Jetpack Compose + WebRTC** and a ready-to-deploy **Node.js (Express + Socket.IO + SQLite)** backend with **per-device email OTP authentication**.

---

## Features

- **Long-Distance Internet Chat**: Real-time 1:1 messaging over Socket.IO with offline persistence, typing indicators, online presence, unread badges, and sent / delivered / read ticks.
- **Voice & Video Calls**: Peer-to-peer WebRTC calling (`stream-webrtc-android`) with STUN + optional TURN support for strict 4G/5G NATs, mute, speakerphone, camera toggle, camera switch, call timer, and call history.
- **Media Sharing**: Photos (inline preview + full-screen viewer), videos, recorded voice notes (`.m4a` with inline audio player), and documents/files (up to 25 MB).
- **Email Authentication Per Device**: Register and sign in with email + password. Every **new Android device** must verify via a **6-digit email OTP code** before access is granted. View and remotely **revoke** any authenticated device in **Profile & Devices**.
- **Customizable Theme Engine**:
  - Display Mode: **System / Light / Dark / AMOLED Pure Black**
  - **8 Accent Colors**: Emerald, Ocean Blue, Indigo, Coral Sunset, Royal Rose, Amber Gold, Arctic Teal, Graphite
  - **6 Chat Wallpapers**: Subtle Grid, Midnight Aurora, Ocean Mist, Warm Sand, Emerald Night, Solid Minimal
  - **3 Bubble Shapes**: Classic, Modern Pill, Crisp Sharp
  - **4 Text Sizes**: Small, Normal, Large, Extra Large
  - Synced across devices to your account profile!
- **Instant Preview Mode**: Open the APK and tap **Preview Mode** to explore chats, themes, wallpapers, voice notes, and simulated calling immediately before deploying your server.

---

## 1. Deploy the Backend Server (for Two Long-Distance Phones)

Two phones on different internet connections need the PulseChat Node.js server running on a public HTTPS URL.

### Option A: Render (Free Tier / Docker)
1. Push this `PulseChat/` folder to a GitHub repository.
2. Go to [Render](https://render.com) → **New +** → **Web Service** (or **Blueprint** using `server/render.yaml`).
3. Root/Docker path is already configured in `server/render.yaml` (`./server/Dockerfile`).
4. Set environment variables (see below).
5. Copy the public URL Render gives you (e.g. `https://pulsechat-server.onrender.com`).

### Option B: Run with Docker on any VPS
```bash
cd server
cp .env.example .env
# Edit .env with your JWT_SECRET and Gmail SMTP credentials
docker build -t pulsechat-server .
docker run -d -p 3000:3000 --env-file .env \
  -v $(pwd)/data:/data \
  -v $(pwd)/uploads:/uploads \
  --name pulsechat pulsechat-server
```

### Option C: Local Development (Node.js 22+)
```bash
cd server
cp .env.example .env
npm install
npm start
```

### Automated Smoke Test
```bash
cd server
npm run test:smoke
```
(Starts verification against `TEST_BASE_URL`, default `http://127.0.0.1:3999`.)

---

## 2. Configure Email 6-Digit OTP Verification (Gmail SMTP)

To send real 6-digit OTP codes to users' emails:
1. On your Google Account, turn on **2-Step Verification**.
2. Go to **Google Account → Security → App passwords**.
3. Create an App Password for "PulseChat" and copy the 16-character password.
4. Set these variables on your server:
   ```env
   SMTP_HOST=smtp.gmail.com
   SMTP_PORT=587
   SMTP_SECURE=false
   SMTP_USER=your.gmail@gmail.com
   SMTP_PASS=your-16-char-app-password
   SMTP_FROM=PulseChat <your.gmail@gmail.com>
   ALLOW_DEV_OTP=false
   ```
> When SMTP credentials are left empty and `ALLOW_DEV_OTP=true`, the server prints OTP codes in its console logs and shows a dev hint in the app so you can test right away. Always set `ALLOW_DEV_OTP=false` for production!

---

## 3. Optional TURN Server (Best Reliability for Strict Mobile Data NATs)

Google & Cloudflare public STUN servers are enabled automatically and work for most Wi-Fi and home internet calls. If two phones on strict carrier 4G/5G/symmetric NAT fail to connect video/audio, add a TURN server (such as Metered.ca free tier or self-hosted `coturn`):
```env
TURN_URL=turn:your-turn-host:3478
TURN_USERNAME=your-turn-user
TURN_CREDENTIAL=your-turn-password
```

---

## 4. Install & Connect the Android APK

1. Copy the compiled APK (`PulseChat.apk` / `android/app/build/outputs/apk/release/app-release.apk`) to both Android phones.
2. Open the APK and allow **Install unknown apps** when prompted.
3. On the Sign-In screen, tap **Server URL** and enter your deployed HTTPS URL (e.g. `https://pulsechat-server.onrender.com`).
4. Tap **Test Connection** to confirm the server is reachable.
5. Register Device A with Email + Password → enter the 6-digit OTP code.
6. Register Device B with a second Email + Password → enter its 6-digit OTP code.
7. Tap the **New Chat** button and enter the other phone's verified email address to start chatting, sharing media, and calling over the internet!

---

## 5. Build the APK Yourself

Requires JDK 17/21, Gradle 8.8+, and Android SDK 35:
```bash
cd android
gradle assembleRelease
# Output: android/app/build/outputs/apk/release/app-release.apk
```
*(The release build currently uses the debug signing config for easy sideloading. Replace it with your own keystore before publishing to Google Play.)*
