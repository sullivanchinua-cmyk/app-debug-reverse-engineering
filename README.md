# Enugu Smart Bus (ETC) APK Reverse Engineering

**App Name:** ETC – Enugu Transit Control / Enugu Smart Bus  
**Package ID:** enugubustransit.com  
**Build:** app-debug.apk (debug)  
**Framework:** Capacitor hybrid app  

## High-level Analysis

This is a production-style transit booking and control app focused on Enugu State, Nigeria (terminals: Abakpa, Gariki, Holy Ghost, Nsukka, etc.).

### Key Features (from assets)
- Home, map, search, route cards, ticket booking, history
- AI assistant (`ai.html`)
- In-app chat with friends, media sharing, classroom/lecture features
- Offline support
- Notifications (local + push)
- Geolocation
- Encrypted local database (SQLCipher)

### Tech Stack
- **Frontend**: HTML/JS/CSS (Capacitor webDir)
- **Native**: Capacitor core + plugins:
  - @capacitor/app, geolocation, local-notifications, push-notifications
  - @capacitor-community/sqlite
  - Custom: etc-device-files, etc-alarm
- **Backend services**:
  - Firebase Realtime Database for chat
  - Cloudflare R2 for file storage (photos, voice, docs)
- **Native libs**: libsqlcipher.so (multiple ABIs), datastore_shared_counter

### REA / JADX Notes
- Use REA with JADX backend for class-level inspection of the Java/Kotlin bridge and custom plugins.
- Main business logic lives in the web layer (easy to inspect via extracted assets).
- To install REA: `npx rea-agents@latest setup` (requires compatible Node).
- JADX 1.5.7 available in environment for CLI decompilation.

Repo contains the original APK.
