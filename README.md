# RetroChat

PIN-based messaging, group chat, voice/video calling, and mini-game application inspired by MSN Messenger and BBM PIN chat. It requires no phone number, email address, or sign-up form.

On first launch, each device creates an 8-character hexadecimal PIN, a 32-character device token, and an ECDH P-256 keypair stored locally. It runs as a web app and PWA on Railway, and builds as Android (`.apk`) and iOS (`.ipa`) packages through Capacitor.

## Privacy and encryption

On first launch, the client generates a random 8-character PIN (for example `2A8F9C3B`) and a secret token stored locally. No phone number, email, or contact list upload is needed.

Direct messages (text, replies, photos, media URLs, GPS locations, edits) are encrypted with Web Crypto ECDH (P-256), SHA-256 KDF, and AES-256-GCM (`crypto.js`). Each friend profile shows a 12-digit and 4-emoji safety fingerprint to check for interception.

Presence updates go only to users who have your PIN in their contacts. The app supports view-once media, timed self-destruct timers (3s, 5s, 10s, 30s), delete-for-everyone with server media removal, and optional 24-hour auto-delete.

Backups (`extras.js`) export your PIN, keys, contacts, groups, and chat history into a passphrase-protected `.rcbak` file encrypted with PBKDF2 (120,000 iterations) and AES-256-GCM.

## Screenshots

### Chats and groups
Profile card with copy/share PIN, status or Spotify Now Playing bar, and collapsible groups (`GRUPLAR`, `ONLINE`, `OFFLINE`) with unread counts and PWA badges.

<img src="screenshots/chats.png" width="320" alt="RetroChat Main Screen" />

### Conversation room
Supports E2EE text, voice notes, emoji reactions, replies, in-chat search, pinned messages, editing, forwarding, files/videos up to 30 MB via HTTP Range streaming, GPS cards, and expiring media. Nudge shakes the recipient screen, plays the alert sound, and triggers vibration (`@capacitor/haptics` or Web Vibration API). Includes 8 animated backgrounds.

<img src="screenshots/chat-room.png" width="320" alt="RetroChat Conversation and Night Mode" />

### PIN, QR code, and group creation
Add friends by 8-character PIN, scan a QR code live (`jsQR`), import a QR image, show your own QR code, or create a PIN group chat with custom icon and member controls.

<img src="screenshots/qr-add.png" width="320" alt="RetroChat QR Code and PIN Add" />

### Settings and themes
Covers profile, appearance, notifications/sound, chats, and test tools. Includes day/night toggle, font scaling (80% to 140%), 14 color presets plus custom picker, 6 synthesized ringtones, animated emoji avatars, PIN reset, and encrypted backups.

<img src="screenshots/settings.png" width="320" alt="RetroChat Appearance and Theme Settings" />

### Calls, push notifications, and mini-games
Voice and video calls (`webrtc.js`) use dynamic STUN/TURN servers (`/rtc/ice-servers`) and bidirectional ICE restart across Wi-Fi and mobile handoffs, with a 40s ring timeout and call history.

Background alerts use Web Push VAPID (`sw.js`, `push.js`) and optional Firebase Cloud Messaging (`FCM_SERVICE_ACCOUNT_JSON` or `FCM_SERVER_KEY`).

Chat rooms include real-time Tic-Tac-Toe (XOX), Rock-Paper-Scissors, and Connect 4 (`games.js`).

### Install page (`/indir`)
Detects Android, iOS, or desktop and offers WebAPK install, Safari Home Screen instructions, or direct web launch.

<img src="screenshots/download.png" width="320" alt="RetroChat Download Page" />

## Architecture

```mermaid
flowchart LR
    Client["Web / PWA / Capacitor (Android & iOS)"] -->|"WebSocket (ws) + ECDH/AES-256-GCM"| Server["Node.js Server (server/index.js)"]
    Client -->|"HTTP Range (/media/upload, /media/:id)"| Server
    Client <-->|"WebRTC P2P (Audio/Video)"| Peer["Peer Device"]
    Server -->|"STUN/TURN (/rtc/ice-servers) & Signaling"| Client
    Server -->|"VAPID Web Push / FCM"| Client
    Server --> Store["Atomic JSON Store + Offline Queue"]
```

## Live app and downloads

- Web app and PWA: [https://retrochat-server-production.up.railway.app](https://retrochat-server-production.up.railway.app)
- Download page (`/indir`): [https://retrochat-server-production.up.railway.app/indir](https://retrochat-server-production.up.railway.app/indir)
- Android (`.apk`): [retrochat.apk](https://github.com/EmreOuzouns/RetroChat/releases/latest/download/retrochat.apk)
- iOS (`.ipa`): [retrochat.ipa](https://github.com/EmreOuzouns/RetroChat/releases/latest/download/retrochat.ipa)

## Project structure

- `server/index.js`: Node.js + WebSocket (`ws`) backend with PIN auth, atomic JSON storage, scoped presence, HTTP Range media endpoints (`/media/upload`, `/media/:id`), public key relay, group rooms, offline queues, Web Push/FCM, `/rtc/ice-servers`, WebRTC signaling, and static `www/` serving.
- `www/index.html`, `www/css/style.css`: Single-page UI with day/night themes and CSS color variables.
- `www/js/app.js`: Chat UI, settings, themes, emoji picker, media viewer, Spotify OAuth PKCE status, and `localStorage`/`IndexedDB` storage.
- `www/js/crypto.js`: Web Crypto ECDH P-256 + AES-256-GCM engine and safety fingerprint helper.
- `www/js/transport.js`: WebSocket client with auto-reconnect, outbox queue, wire encryption, and media uploads.
- `www/js/groups.js`: Group creation, member management, and group messaging/nudges.
- `www/js/extras.js`: In-chat search, pin, edit, forward, and PBKDF2 + AES-256-GCM backups.
- `www/js/webrtc.js`: WebRTC voice/video calls with dynamic STUN/TURN and ICE restart.
- `www/js/voice.js`: Voice note recording (Opus WebM / MP4 AAC) and upload.
- `www/js/games.js`: Real-time XOX, Rock-Paper-Scissors, and Connect 4.
- `www/js/push.js`, `www/sw.js`: Service worker (`retrochat-v7`), Web Push subscriptions, and icon badges.
- `www/js/haptics.js`, `www/js/qr.js`, `www/js/native.js`: Haptics, QR scan/generate, and Capacitor bridges.
- `android/`, `ios/`, `.github/workflows/build-mobile.yml`, `Dockerfile`, `railway.json`: Native projects, mobile release workflow, and Railway container configuration.

## Running locally

### Server
```bash
git clone https://github.com/EmreOuzouns/RetroChat.git
cd RetroChat/server
npm install
npm start
```

Open `http://localhost:3000` (or `http://localhost:3000/indir`).

Optional environment variables:
- `DATA_DIR`: Persistent directory for `store.json` and `media/`
- `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`: Fixed Web Push VAPID keys
- `TURN_URL`, `TURN_USERNAME`, `TURN_CREDENTIAL`: Custom TURN relay credentials
- `FCM_SERVICE_ACCOUNT_JSON` (or `FCM_SERVER_KEY`): Native Android/iOS FCM delivery

### Native builds (Capacitor)
```bash
npm install
npx cap sync
npx cap open android
npx cap open ios
```

## License

MIT License. See [LICENSE](LICENSE).
