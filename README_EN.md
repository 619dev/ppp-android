# PaperPhonePlus — Android Client

🌐 **其他语言 / Other Languages:** [中文](README.md)

> This repository is the **Android native client** (Capacitor-wrapped) of [PaperPhonePlus](https://github.com/619dev/Paperphone-plus), built from the upstream frontend codebase for Google Play and sideload distribution.

[![Upstream](https://img.shields.io/badge/Upstream-619dev%2FPaperphone--plus-blue?logo=github)](https://github.com/619dev/Paperphone-plus)
[![React](https://img.shields.io/badge/React-19-blue)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue)](#)
[![Capacitor](https://img.shields.io/badge/Capacitor-8-green)](#)
[![Version](https://img.shields.io/badge/Version-2.8.5-orange)](package.json)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](LICENSE)

[![Google Play](https://img.shields.io/badge/Google%20Play-Download-green?logo=google-play)](https://play.google.com/store/apps/details?id=com.fm619.paperphoneplus)

---

## 📖 Overview

PaperPhonePlus is a WeChat-style end-to-end encrypted instant messaging application. This repository contains the Android native client, which uses [Capacitor](https://capacitorjs.com/) to package the React + TypeScript frontend into an Android APK/AAB.

### Key Features

| Feature | Description |
|---------|-------------|
| 🔐 End-to-End Encryption | X25519 + XSalsa20-Poly1305, per-message ephemeral keys and Ed25519 signatures |
| ✅ Identity Verification | Mutual verification using a shared text-appearance password, identity-change warnings and signature status |
| 🗝️ Secure Local Keys | Identity and group Sender Keys are protected by Android Keystore; chat caches use a device-bound AES-256-GCM key |
| 📹 Video/Voice Calls | LiveKit SFU for both direct and group calls (up to 100 participants), with discussion and lecture modes |
| 🎙️ Real-time Voice Changer | Voice messages & calls support 3 modes (0.8x / 1.0x / 1.2x) |
| 📱 Session Persistence | Keeps users signed in through network loss, ordinary authorization failures, and server URL changes; signs out only on an explicit server revocation |
| 📴 Offline Access | Account-isolated caching for contacts, groups, chats, Moments, Timeline, and media keeps previously loaded content available offline |
| 👥 Group Chat | Up to 2,000 members; new messages use Sender Key encryption and identity signatures with historical key epochs |
| 💬 Rich Messaging | Text, images, video, files, voice messages, message replies, emoji panel, Telegram sticker packs, read receipts |
| 🌐 Moments | Post updates (text + images/video), likes, comments, tag-based visibility |
| 📰 Timeline | Xiaohongshu-style public feed with waterfall layout, anonymous posting |
| 🔔 Push Notifications | Native FCM + ntfy push |
| 🌐 Multi-language | Chinese, English, Japanese, Korean, French, German, Russian, Spanish |
| 🔑 Two-Factor Auth | Google Authenticator-compatible TOTP with 8 recovery codes |
| 📷 QR Code Scanning | Scan to add friends or join groups |

### Changelog

The complete release history has moved to [changelog.md](changelog.md).

Version 2.8.5 syncs shared frontend `e77042e`. After an administrator resets an account’s identity, the user can enroll fresh keys at authenticated sign-in. Android protects staged keys with Keystore-backed storage so enrollment can resume after an interrupted login.

### 2.8.5 Upgrade and Validation

Account deletion and password recovery require upstream server 2.6.7 or later. Back up MySQL before upgrading. Startup migrates MySQL and initializes inactivity tracking from existing activity. The first cleanup runs at startup, followed by hourly checks. Use the upgraded server to verify account deletion settings, password recovery and session revocation. On Android, check the profile footer, identity check mark, group signature status and emoji picker.

Federation requires a compatible upstream server. Deploy with the MySQL group migration fix in `b436003`. Enable public publishing on the source and enable the source in the reader’s admin dashboard. After upgrading, administrators can repair existing friendships for one user or all users from the dashboard.

Existing Timeline covers can be repaired through server maintenance. Upstream `2b58260` handles legacy upload URLs and removes black covers after their last reference is cleared.

Upgrade the server and all call participants together. Android WebView must support Web Crypto, Workers and WebRTC encoded transforms.

Identity reset requires server 2.8.5. It revokes existing sessions. History encrypted to the previous identity may become unreadable, and contacts need to verify the new identity.

```bash
npm run test:security
npm run test:attachments
npm run test:media-cache
npm run test:federated-chat
npm run test:timeline
npm run test:i18n
npm run build
```

---

## 🔐 Extra-encrypted text appearance: design and security boundary

This feature is **extra insurance on top of the existing end-to-end encryption (E2EE)**. It does not replace E2EE with a visual encoding, and it never bypasses or weakens the original encryption. In 2.8.5, signed private messages use X25519 key agreement, XSalsa20-Poly1305 encryption and Ed25519 signatures; groups use Sender Key encryption and Ed25519 signatures. Identity private keys and group Sender Keys remain protected by Android Keystore.

When enabled, outgoing private messages use the following steps. New group messages use Sender Key encryption and Ed25519 signatures directly. Earlier group messages with text-appearance encryption can still be read with their original password.

1. The sender first protects the message body with the extra password shared by both private-chat participants. PBKDF2-SHA-256 (210,000 iterations and a random salt) derives an AES-256-GCM key; every message has an independent random IV and an authentication tag for integrity.
2. The complete extra-encryption frame (version, salt, IV, and ciphertext) is then encoded with one of eight selectable text appearances. This is not merely decorative character substitution: the visible characters carry the extra encrypted ciphertext.
3. The client encrypts the appearance ciphertext through the private-chat E2EE path and sends the resulting ciphertext with delivery metadata.
4. The recipient reverses the order: first decrypt the original private-chat E2EE layer, then decode the text-appearance frame and decrypt the body with the extra password.

The extra password is never uploaded, synchronized automatically, or distributed by the server. Both people in a private chat must set the same password. Text appearances do not need to match: every message carries its own appearance identifier, so the recipient automatically detects and decodes the sender's choice. For example, one person may send Buddhist text while another sends Hangul; if the extra password matches, both decrypt normally. A user's appearance setting controls only the ciphertext appearance of messages they send. If the password is missing, locked, or different, messages are still sent and received normally and the original E2EE layer still decrypts successfully, but the app can display only the appearance ciphertext—not the original text.

The app does not persist the extra password. While unlocked it exists only in the current process memory; locally, the app stores only a random salt and AES-GCM verification data used to check whether an entered password is correct. Users can lock immediately or automatically 5, 15, 30, or 60 minutes after the app leaves the foreground. If text appearance is locked, open Profile → Message privacy to unlock it manually. This layer adds an independent shared secret beyond E2EE; it does not replace a strong password, device lock, or system secure storage, and it cannot provide absolute protection on a fully compromised device while the password remains in memory.

## 🏗️ Architecture

```
ppp-android/
├── android/                  # Capacitor Android native project
├── src/                      # React + TypeScript frontend source
│   ├── App.tsx               # Router + auth guard
│   ├── index.css             # PaperPhone design system (light/dark and accessibility preferences)
│   ├── main.tsx              # React entry point
│   ├── api/                  # HTTP client + WebSocket client
│   ├── components/           # UI components (TabBar, call overlay, QR code, etc.)
│   ├── contexts/             # React contexts
│   ├── crypto/               # Encryption modules
│   │   ├── ratchet.ts        # ECDH + XSalsa20-Poly1305 encryption
│   │   ├── keystore.ts       # Android Keystore-backed private key persistence
│   │   └── groupCrypto.ts    # Group encryption (Sender Key protocol)
│   ├── hooks/                # Custom hooks
│   │   └── useGroupCall.ts   # LiveKit group meetings and host controls
│   ├── i18n/                 # Internationalization
│   ├── pages/                # Page components
│   ├── store/                # Zustand state management
│   └── utils/                # Utility functions
│       ├── messagePayload.ts # Compatible message body and reply metadata encoding
│       ├── offlineCache.ts   # Account-isolated offline data and media cache
│       ├── stickerCache.ts   # Persistent Telegram sticker cache
│       └── session.ts        # Session termination detection and safe sign-out
├── capacitor.config.ts       # Capacitor configuration
├── vite.config.ts            # Vite build configuration
├── package.json              # Dependency management
└── google-services.json      # Firebase config (FCM push)
```

### Tech Stack

- **Frontend Framework**: React 19 + TypeScript 5.7
- **Build Tool**: Vite 6
- **State Management**: Zustand 5
- **Native Bridge**: Capacitor 8 (Android)
- **Crypto Library**: libsodium-wrappers-sumo (WebAssembly, Curve25519 / XSalsa20-Poly1305)
- **Compatibility Crypto Dependency**: crystals-kyber-js remains available; the 2.8.5 signed path uses X25519. The current registration field `kem_pub` carries an Ed25519 signing public key, not a working post-quantum registration key.
- **Video Calls**: LiveKit SFU with client SDK 2.26.3 (direct and group calls)
- **Push Notifications**: Firebase Cloud Messaging (FCM)
- **UI Icons**: Lucide React
- **Animations**: Lottie Web
- **QR Code**: qrcode + jsqr

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) ≥ 22.22
- [Android Studio](https://developer.android.com/studio) + Android SDK
- JDK 21 (the Gradle configuration uses Temurin 21)
- Android SDK Platform 36; `minSdkVersion 24`, `targetSdkVersion 36`

### Installation & Build

```bash
# 1. Clone the repository
git clone <repo-url> && cd ppp-android

# 2. Install dependencies
npm ci

# 3. Build the frontend
npm run build

# 4. Sync to Android project
npx cap sync android

# 5. Open in Android Studio
npx cap open android
```

### Development Mode

```bash
# Start the frontend dev server
npm run dev

# In another terminal, run Android with live reload
npx cap run android --livereload --external
```

> **Note**: In development mode, you need to configure the backend server address. You can manually enter the backend URL on the login page, e.g., `https://your-server.com`.

---

## 🔧 Configuration

### Capacitor Configuration

Core settings are in [capacitor.config.ts](capacitor.config.ts):

| Setting | Value | Description |
|---------|-------|-------------|
| `appId` | `com.fm619.paperphoneplus` | Android application package name |
| `appName` | `PaperPhonePlus` | App display name |
| `webDir` | `dist` | Frontend build output directory |
| `androidScheme` | `https` | Required for WebRTC and crypto APIs |

### Firebase Push Configuration

1. Create a project in [Firebase Console](https://console.firebase.google.com) and add an Android app
2. Download `google-services.json` and place it in the project root
3. Configure FCM credentials on the backend server (see [upstream docs](https://github.com/619dev/Paperphone-plus#配置-fcmcapacitor-原生-android-app))

---

## 📦 Building for Release

### Build Release APK/AAB

```bash
# Build the frontend
npm run build

# Sync to Android project
npx cap sync android

# Validate native code and build a test APK
cd android
./gradlew --no-daemon assembleDebug lintRelease

# Supply the correct signing environment variables before building release artifacts
./gradlew --no-daemon bundleRelease assembleRelease
```

### Signing Configuration

Release signing uses `paperphone-release.keystore` with `KEYSTORE_PASSWORD` and `KEY_PASSWORD` supplied securely in the local environment. Do not commit credentials. Supply credentials matching the existing keystore before generating signed release artifacts; do not rely on fallback passwords.

The application version is `2.8.5`, Google Play `versionCode` is `28005`, and the profile footer displays `PaperPhonePlus v2.8.5`. Release builds use R8 and restrict native libraries to `arm64-v8a`. Release outputs are `android/app/build/outputs/bundle/release/app-release.aab` and `android/app/build/outputs/apk/release/app-release.apk`. Use the AAB for Google Play and the signed APK for GitHub Releases.

---

## 🔗 Related Projects

| Project | Description |
|---------|-------------|
| [Paperphone-plus](https://github.com/619dev/Paperphone-plus) | Upstream main repository (frontend + backend) |
| [ppp-win](https://github.com/619dev/ppp-win) | Windows desktop client |
| [ppp-mac](https://github.com/619dev/ppp-mac) | Mac desktop client |

---

## 🔒 Security Model

- Identity private keys, group Sender Keys and identity trust records use Android Keystore-backed native storage. Chat caches are encrypted per account; decrypted message bodies remain in process memory.
- Private messages use per-message ephemeral X25519 keys and XSalsa20-Poly1305 encryption. Ed25519 signatures bind sender, recipient, message type and ciphertext; group signatures also bind the group, key epoch and message context.
- Mutual private-chat verification uses password-protected challenges and receipts. Group signatures are checked against server-published public keys. Membership changes rotate Sender Keys.
- The server sees ciphertext, public identity/signing keys and delivery metadata. Message signing does not end-to-end encrypt uploaded file bytes.
- See [tests/README.md](tests/README.md) for the protocol, boundaries and manual acceptance checks.

---

## 📄 License

This project is licensed under the [GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE), consistent with the upstream repository [619dev/Paperphone-plus](https://github.com/619dev/Paperphone-plus).

In summary:
- ✅ Free to deploy and use by individuals and enterprises
- ✅ Modification is permitted
- ⚠️ If you provide a modified version as a network service, you must release the modified source code
- ⚠️ Derivative works must use the same license (AGPL-3.0)
- ⚠️ Original copyright notices and license information must be preserved

See the full license text in the [LICENSE](LICENSE) file.

---

## 🤝 Contributing

Contributions via Issues and Pull Requests are welcome!

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📬 Contact

- Telegram Group: https://t.me/+vHJtvWJY_gEyMTUx
- Upstream Issues: https://github.com/619dev/Paperphone-plus/issues
