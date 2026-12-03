# IndiGram

**IndiGram** is a cross-platform (Android, iOS, and Web PWA) real-time encrypted messaging, group/channel, stories, and WebRTC voice/video calling application built with **Expo (React Native)**, **Expo Router**, **Supabase**, and **Zero-Knowledge End-to-End Encryption (E2EE)**.

---

## Key Features

### Messaging & Media
- **1-on-1 Direct Messaging**: Real-time text, replies, forwarding, reactions, message editing, **Delete for Me**, and **Delete for Everyone** (tombstone + instant peer-to-peer broadcast).
- **Rich Media Sharing**: Photos, multi-image albums, videos (with thumbnail & aspect-ratio caching), voice notes (waveform playback), documents, GIFs, and stickers.
- **Offline-First & Outbox Queue**: Local persistence via **SQLite** on Mobile (`lib/services/local-db.service.native.ts`) and **IndexedDB** on Web (`lib/services/local-db.service.web.ts`), paired with `OutboxService` (`lib/services/outbox.service.ts`) for resilient retries and mid-flight send cancellation.
- **0ms Optimistic UI**: Instant chat room opening and live home conversation banner updates (`sent`, `delivered`, `seen` ticks and media previews).

### Groups, Channels & Stories
- **Group Chats**: Role-based permissions (`creator`, `admin`, `member`), invite links, member management, replies, reactions, and media sharing.
- **Broadcast Channels**: Public/private channels, scheduled posts, polls, comments, and silent notices.
- **Stories**: Photo/video/text stories with background music (`story-music.service.ts`), view tracking, and story replies.

### WebRTC Voice & Video Calling
- **1-on-1 Voice & Video Calls** (`lib/services/webrtc-call.service.ts`, `lib/services/call-signaling.service.ts`):
  - Full-screen and **draggable Picture-in-Picture (PiP)** video call modal with front/back camera switching and local/remote stream swapping.
  - Minimizable voice call banner in the global header with mute, speaker, and end controls.
  - Hardware back-button minimization during active calls.
  - Per-chat call history bubbles and a dedicated Call History screen with search and multi-select deletion (Mobile).

### Multi-Device Web Companion
- **QR Code & OTP Web Login**:
  - **QR Code Pairing**: Browser generates a single-use `session_token` + ephemeral `e2eeSecret`; Android scans, encrypts auth tokens and local chat history snapshot, and stages `awaiting_browser` until the browser finishes syncing and confirms `authorized`.
  - **Web OTP Login**: Server-side `web-otp-auth` Edge Function generates salted SHA-256 OTPs, delivers the code to the user's **IndiGram Security** service chat + Expo Push Notification, and verifies with attempt rate-limiting.
- **Linked Devices Management**: View active Web sessions and terminate individual or all linked sessions in real time, updating both the Linked Devices modal and Official Security Service Chat.

---

## Security & End-to-End Encryption Architecture

1. **Zero-Knowledge Direct Message E2EE (`lib/services/e2ee.service.ts`)**:
   - Uses `@noble/curves` (**X25519** / **Ed25519**), `@noble/hashes` (**HKDF-SHA256**), and `@noble/ciphers` (**XChaCha20-Poly1305**).
   - Identity keys are stored in hardware-backed `expo-secure-store` on Native and WebCrypto/IndexedDB-protected storage on Web.
   - Public key bundles are published to `public.user_key_bundles`; `indigram_msg_v2:` envelopes include both recipient-sealed ciphertext and a sender-self-sealed payload (`indigram-sender-seal-v2`) so the sender's own device can decrypt sent history without storing plaintext on the server.
   - Safety numbers (`getSafetyNumber`) allow out-of-band key verification.
2. **Encrypted Media & Cloud Backups**:
   - Media files and cloud backups use authenticated encryption (`XChaCha20-Poly1305`) before upload to private Supabase Storage buckets (`chat_media`, `stories`).
3. **Strict Row-Level Security (RLS) & Server-Side Auth**:
   - `supabase/migrations/20261203_p0_security_rls_and_storage.sql` & `20261203_fix_qr_login_rls.sql` enforce `auth.uid()::text`-scoped RLS across `profiles`, `messages`, `chat_requests`, `stories`, `channels`, `channel_members`, and `web_auth_sessions`, with `SECURITY DEFINER` RPCs for unauthenticated QR polling (`poll_qr_login_session`), browser confirmation (`confirm_qr_login_session`), and official security alerts (`send_security_service_alert`).
   - `supabase/functions/web-otp-auth/index.ts` handles Web OTP generation, salted SHA-256 hashing, 5-attempt lockout, and server-side push dispatch.
4. **Web Security Headers (`netlify.toml`)**:
   - Enforces `Content-Security-Policy`, `Strict-Transport-Security` (`preload`), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, and `Permissions-Policy`.

---

## Tech Stack

- **Framework**: Expo SDK 58 (`expo`, `expo-router`, React 19, React Native 0.88)
- **Backend & Realtime**: Supabase (PostgreSQL, Auth, Edge Functions, Realtime Broadcast & Postgres Changes, Storage)
- **Cryptography**: `@noble/ciphers`, `@noble/curves`, `@noble/hashes`, `expo-crypto`, `expo-secure-store`
- **Calling**: `react-native-webrtc`, `@config-plugins/react-native-webrtc`
- **Media & UI**: `expo-image`, `expo-video`, `expo-audio`, `react-native-reanimated` 4, `expo-blur`
- **Notifications**: `expo-notifications`, custom native module `modules/indigram-notifications`

---

## Getting Started

### Prerequisites
- Node.js 20+
- Expo CLI / EAS CLI (`npm i -g eas-cli`)
- Netlify CLI (`npm i -g netlify-cli`) for Web deployments
- Supabase project with migrations applied

### Installation
```bash
npm install
```

### Environment Variables
Create `.env` (never commit `.env.local` or service keys):
```env
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
EXPO_PUBLIC_GIPHY_API_KEY=your-giphy-key
```

### Running Locally
```bash
# Start Expo dev server
npm start

# Run on Android
npm run android

# Run on Web
npm run web
```

### Verification & Testing
```bash
# TypeScript check
npm run typecheck

# Unit & smoke tests
npm test

# Expo SDK compatibility diagnostics
npm run doctor
```

---

## Building & Deploying

### Web (Netlify)
```bash
npm run build:web
netlify deploy --prod --dir=dist
```

### Android APK (EAS Cloud)
```bash
# Preview APK (universal or arm64)
npm run build:apk
npm run build:apk:arm64
```

### Supabase Setup
1. Apply SQL migrations in `supabase/migrations/` (`20261203_p0_security_rls_and_storage.sql`, `20261203_p1_e2ee_key_bundles.sql`, `20261203_p2_features.sql`, `20261203_fix_channel_rls_recursion.sql`, `20261203_fix_qr_login_rls.sql`).
2. Apply `supabase/push_notifications_trigger.sql` in the SQL Editor.
3. Deploy the Edge Function:
   ```bash
   supabase functions deploy web-otp-auth
   ```
