# Memoir

A quiet, single-file daily journaling web app with real-time cloud sync, Google & Email/Password sign-in, optional PIN lock with AES-GCM local vault encryption, and zero build step.

**Live site (GitHub Pages):** `https://manthan1816.github.io/MEMOIR/`
**Privacy Policy:** `https://manthan1816.github.io/MEMOIR/privacy.html`

## Features

- **5 curated 60-30-10 dark/light color palettes** — Black & Gold, Dark Cocoa & Rose, Dark Forest & Green, Charcoal & Amber, and Dark Plum & Peach (with synced theme/palette preferences).
- **Silent auto-save & manual save** — daily headline, mood selector, highlight of the day, up to 3 daily goals, quick layouts, tags, and `Ctrl/Cmd + S`.
- **Today's Spendings tracker** — optional daily expense log with currency switcher (`₹` / `$` / `€` / `£`), live daily total, and Monthly / Daily Avg / All-Time stats.
- **50 Mood-Matched Idea Prompts** — 10 tailored prompts per mood (Great, Good, Okay, Tired, Rough) that refresh automatically as you switch moods.
- **Voice-to-Text Dictation** — compact microphone button in the editor toolbar using the Web Speech API (automatically hidden on unsupported browsers).
- **"On This Day" / Memory Card** — quiet sidebar card highlighting entries from 1 year ago, 1 month ago, or a random past memory with 1-click open and shuffle.
- **Monthly Wrap-Up & Stats Heatmap** — "This Month" summary (days written, top mood, words written, spent), 7-level rank ladder, streak milestones, 16-week clickable activity heatmap, mood breakdown, and top tags.
- **Grammar Fixer** — checks spelling & grammar via LanguageTool with an offline rule-based fallback, side-by-side preview, and one-click undo.
- **File & photo attachments** — drag & drop or pick up to 4 files/day with automatic image compression, lightbox preview, and download (cloud-budgeted to 700 KB/day).
- **Privacy & local security** — 4–6 digit salted SHA-256 PIN lock, auto-lock on tab switch / 5-min idle, optional AES-GCM-256 encrypted `localStorage` vault, and standalone [`privacy.html`](./privacy.html).
- **Backup & restore** — export as Markdown (`.md`) or JSON (`.json`), and restore from JSON backups on any device.
- **Cloud Sync (Firebase)** — Google Sign-In (web popup + native Android bridge) & Email/Password auth (with password reset) + real-time two-way Firestore sync across devices.
- **Installable PWA & Signed Android APK** — `manifest.json`, `sw.js`, PNG icons, and automated GitHub Actions build producing a signed `Memoir.apk`.

## Firestore Data Paths

- Entries: `/artifacts/daily-summary-app/users/{userId}/entries/{dateKey}` (`YYYY-MM-DD`)
- UI Preferences: `/artifacts/daily-summary-app/users/{userId}/preferences/ui`

## Firestore Security Rules

The exact rules used by this project are stored in [`firestore.rules`](./firestore.rules). Every path is locked down with strict default-deny so only the signed-in owner (`request.auth.uid == userId`) can read, create, update, or delete their own entries and UI preferences, with schema validation and size limits:

```javascript
rules_version = '2';

// ===============================================================
// Assumed Data Model
// ===============================================================
//
// Application: Memoir (daily journaling web app)
// Note: No parent user profile document is created at
// /artifacts/daily-summary-app/users/{userId}; rules therefore do
// NOT require parent document existence checks.
//
// Collection: /artifacts/daily-summary-app/users/{userId}/entries
// Document ID: {dateKey} (format: YYYY-MM-DD, e.g., 2026-12-29)
// Access: Strictly owner-only (request.auth.uid == userId)
// Writes: Client uses setDoc(..., entry, { merge: true }) for both
//   creates and updates (including localStorage sync and JSON restore).
// Fields:
//   - dateKey: string (required, immutable via path match, format ^\d{4}-\d{2}-\d{2}$, equals {dateKey})
//   - title: string (optional, 0..120 chars)
//   - mood: string (optional, enum: 'radiant' | 'calm' | 'neutral' | 'weary' | 'tough' | legacy 'great' | 'good' | 'low')
//   - highlight: string (optional, 0..140 chars)
//   - summary: string (optional, 0..50000 chars)
//   - goals: list (optional, max 3 maps):
//       - id: string (required, 1..128 chars)
//       - text: string (required, 0..90 chars)
//       - done: bool (required)
//   - tags: list (optional, max 30 strings, each 0..60 chars)
//   - spendings: list (optional, max 50 maps):
//       - id: string (required, 1..128 chars)
//       - label: string (required, 1..60 chars)
//       - amount: number (required, 0..100000000)
//   - attachments: list (optional, max 4 maps):
//       - id: string (required, 1..128 chars)
//       - name: string (required, 1..255 chars)
//       - type: string (required, 0..128 chars)
//       - size: number (required, 0..716800 bytes)
//       - dataUrl: string (required, starts with 'data:', max 750000 chars)
//       - isImage: bool (required)
//       - width: number | null (optional, 0..20000)
//       - height: number | null (optional, 0..20000)
//   - createdAt: number (optional, epoch ms, 1..9999999999999)
//       Note: Intentionally allowed to update by owner so JSON backup
//       restores and localStorage re-syncs do not fail.
//   - updatedAt: number (optional, epoch ms, 1..9999999999999)
//
// Document: /artifacts/daily-summary-app/users/{userId}/preferences/ui
// Document ID: ui (exact literal)
// Access: Strictly owner-only (request.auth.uid == userId)
// Writes: Client uses setDoc(prefRef, { theme, palette }, { merge: true })
// Fields (at least one required):
//   - theme: string (optional, enum: 'dark' | 'light')
//   - palette: string (optional, enum: 'obsidian-champagne' | 'velvet-rose' | 'botanical-sage' | 'kiln-ochre' | 'plum-apricot')
//
// ===============================================================

service cloud.firestore {
  match /databases/{database}/documents {

    // ===============================================================
    // Helper Functions
    // ===============================================================

    // Check if the request is from an authenticated user
    function isAuthenticated() {
      return request.auth != null;
    }

    // Check if the authenticated user owns the user-scoped path
    function isOwner(userId) {
      return isAuthenticated() && request.auth.uid == userId;
    }

    // Validate YYYY-MM-DD date key format
    // Note: Regex validates format only, not calendar validity (e.g., Feb 31).
    function isValidDateKey(dateKey) {
      return dateKey is string &&
             dateKey.matches('^\\d{4}-\\d{2}-\\d{2}

## Setup & Deployment Guide

### 1. Firebase Backend Setup
1. This repo is already connected to Firebase project **`memoir-dd661`** (`CUSTOM_CLOUD_CONFIG` is configured in `index.html`).
2. Rules & Auth can be deployed anytime with: `npx -y firebase-tools@latest deploy --only firestore,auth --project memoir-dd661`.
3. Under **Authentication → Sign-in method** in the [Firebase Console](https://console.firebase.google.com/project/memoir-dd661/authentication/providers), verify **Google** and **Email/Password** are enabled.
4. Under **Firestore Database**, the `(default)` database is hosted in **`asia-south1`** (Mumbai) with `firestore.rules` published.
5. Under **Authentication → Settings → Authorized domains**, ensure `manthan1816.github.io` is listed *(do **not** include `https://` or `/MEMOIR/`)*.

### 2. GitHub Pages Setup
1. Push this repo to `https://github.com/Manthan1816/MEMOIR` on branch `main`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, branch **`main`**, folder **`/ (root)`**, then click **Save**.
4. Your site will be live at `https://manthan1816.github.io/MEMOIR/`.

### 3. Android APK (Automated Signed Build via GitHub Actions)
Every push to `index.html`, `icons/**`, or `android-config/**` automatically builds a **signed Capacitor Android APK** (`com.manthan.memoir`, native Google Sign-In, status-bar/cutout safe-area insets) in GitHub Actions:
1. Open the **[Actions tab](https://github.com/Manthan1816/MEMOIR/actions)** on GitHub.
2. Click the latest green **Build Android APK** run.
3. Under **Artifacts**, download **`Memoir-Android-APK`**, unzip it, and install `Memoir.apk` on your Android phone.

*(A standalone Play Store–ready Privacy Policy is published at `https://manthan1816.github.io/MEMOIR/privacy.html`.)*

## Privacy Note

Firebase Web `apiKey` values identify your Firebase project publicly in client-side code — they are not secret passwords. Access to your journal entries is enforced strictly by **Firebase Authentication** and **Cloud Firestore Security Rules**. Keep regular `.json` backups if you enable a local PIN lock, since browser PIN locks have no server-side reset.
);
    }

    // Validate an optional string field bounded by minLen..maxLen
    function isValidOptionalString(data, field, minLen, maxLen) {
      return !(field in data) ||
             (data[field] is string &&
              data[field].size() >= minLen &&
              data[field].size() <= maxLen);
    }

    // Validate an optional epoch-ms timestamp number
    function isValidOptionalEpochMs(data, field) {
      return !(field in data) ||
             (data[field] is number &&
              data[field] > 0 &&
              data[field] <= 9999999999999);
    }

    // Validate an optional image dimension (number or null)
    function isValidOptionalDimension(item, field) {
      return !(field in item) ||
             item[field] == null ||
             (item[field] is number &&
              item[field] >= 0 &&
              item[field] <= 20000);
    }

    // Validate a single goal item inside an entry's goals list
    function isValidGoalItem(item) {
      return item is map &&
             item.keys().hasOnly(['id', 'text', 'done']) &&
             item.keys().hasAll(['id', 'text', 'done']) &&
             item.id is string && item.id.size() > 0 && item.id.size() <= 128 &&
             item.text is string && item.text.size() <= 90 &&
             item.done is bool;
    }

    // Validate goals list (up to 3 goal maps) without unsupported loops
    function isValidGoalsList(goals) {
      return goals is list &&
             goals.size() <= 3 &&
             (goals.size() < 1 || isValidGoalItem(goals[0])) &&
             (goals.size() < 2 || isValidGoalItem(goals[1])) &&
             (goals.size() < 3 || isValidGoalItem(goals[2]));
    }

    // Validate a single tag element at index idx if present
    function isValidTagAt(tags, idx) {
      return tags.size() <= idx ||
             (tags[idx] is string && tags[idx].size() <= 60);
    }

    // Validate tags list (up to 30 strings, max 60 chars each)
    function isValidTagsList(tags) {
      return tags is list &&
             tags.size() <= 30 &&
             isValidTagAt(tags, 0) && isValidTagAt(tags, 1) && isValidTagAt(tags, 2) &&
             isValidTagAt(tags, 3) && isValidTagAt(tags, 4) && isValidTagAt(tags, 5) &&
             isValidTagAt(tags, 6) && isValidTagAt(tags, 7) && isValidTagAt(tags, 8) &&
             isValidTagAt(tags, 9) && isValidTagAt(tags, 10) && isValidTagAt(tags, 11) &&
             isValidTagAt(tags, 12) && isValidTagAt(tags, 13) && isValidTagAt(tags, 14) &&
             isValidTagAt(tags, 15) && isValidTagAt(tags, 16) && isValidTagAt(tags, 17) &&
             isValidTagAt(tags, 18) && isValidTagAt(tags, 19) && isValidTagAt(tags, 20) &&
             isValidTagAt(tags, 21) && isValidTagAt(tags, 22) && isValidTagAt(tags, 23) &&
             isValidTagAt(tags, 24) && isValidTagAt(tags, 25) && isValidTagAt(tags, 26) &&
             isValidTagAt(tags, 27) && isValidTagAt(tags, 28) && isValidTagAt(tags, 29);
    }

    // Validate a single spending item inside an entry's spendings list
    function isValidSpendingItem(item) {
      return item is map &&
             item.keys().hasOnly(['id', 'label', 'amount']) &&
             item.keys().hasAll(['id', 'label', 'amount']) &&
             item.id is string && item.id.size() > 0 && item.id.size() <= 128 &&
             item.label is string && item.label.size() > 0 && item.label.size() <= 60 &&
             item.amount is number && item.amount >= 0 && item.amount <= 100000000;
    }

    // Validate a single spending element at index idx if present
    function isValidSpendingAt(spendings, idx) {
      return spendings.size() <= idx ||
             isValidSpendingItem(spendings[idx]);
    }

    // Validate spending slices of 10 indices each (short-circuits on shorter lists)
    function isValidSpendings0to9(spendings) {
      return spendings.size() <= 0 || (
               isValidSpendingAt(spendings, 0) && isValidSpendingAt(spendings, 1) &&
               isValidSpendingAt(spendings, 2) && isValidSpendingAt(spendings, 3) &&
               isValidSpendingAt(spendings, 4) && isValidSpendingAt(spendings, 5) &&
               isValidSpendingAt(spendings, 6) && isValidSpendingAt(spendings, 7) &&
               isValidSpendingAt(spendings, 8) && isValidSpendingAt(spendings, 9)
             );
    }

    function isValidSpendings10to19(spendings) {
      return spendings.size() <= 10 || (
               isValidSpendingAt(spendings, 10) && isValidSpendingAt(spendings, 11) &&
               isValidSpendingAt(spendings, 12) && isValidSpendingAt(spendings, 13) &&
               isValidSpendingAt(spendings, 14) && isValidSpendingAt(spendings, 15) &&
               isValidSpendingAt(spendings, 16) && isValidSpendingAt(spendings, 17) &&
               isValidSpendingAt(spendings, 18) && isValidSpendingAt(spendings, 19)
             );
    }

    function isValidSpendings20to29(spendings) {
      return spendings.size() <= 20 || (
               isValidSpendingAt(spendings, 20) && isValidSpendingAt(spendings, 21) &&
               isValidSpendingAt(spendings, 22) && isValidSpendingAt(spendings, 23) &&
               isValidSpendingAt(spendings, 24) && isValidSpendingAt(spendings, 25) &&
               isValidSpendingAt(spendings, 26) && isValidSpendingAt(spendings, 27) &&
               isValidSpendingAt(spendings, 28) && isValidSpendingAt(spendings, 29)
             );
    }

    function isValidSpendings30to39(spendings) {
      return spendings.size() <= 30 || (
               isValidSpendingAt(spendings, 30) && isValidSpendingAt(spendings, 31) &&
               isValidSpendingAt(spendings, 32) && isValidSpendingAt(spendings, 33) &&
               isValidSpendingAt(spendings, 34) && isValidSpendingAt(spendings, 35) &&
               isValidSpendingAt(spendings, 36) && isValidSpendingAt(spendings, 37) &&
               isValidSpendingAt(spendings, 38) && isValidSpendingAt(spendings, 39)
             );
    }

    function isValidSpendings40to49(spendings) {
      return spendings.size() <= 40 || (
               isValidSpendingAt(spendings, 40) && isValidSpendingAt(spendings, 41) &&
               isValidSpendingAt(spendings, 42) && isValidSpendingAt(spendings, 43) &&
               isValidSpendingAt(spendings, 44) && isValidSpendingAt(spendings, 45) &&
               isValidSpendingAt(spendings, 46) && isValidSpendingAt(spendings, 47) &&
               isValidSpendingAt(spendings, 48) && isValidSpendingAt(spendings, 49)
             );
    }

    // Validate spendings list (up to 50 spending maps) without unsupported loops
    function isValidSpendingsList(spendings) {
      return spendings is list &&
             spendings.size() <= 50 &&
             isValidSpendings0to9(spendings) &&
             isValidSpendings10to19(spendings) &&
             isValidSpendings20to29(spendings) &&
             isValidSpendings30to39(spendings) &&
             isValidSpendings40to49(spendings);
    }

    // Validate a single attachment map inside an entry's attachments list
    // Uses O(1) prefix slicing instead of regex on potentially large base64 strings.
    function isValidAttachmentItem(item) {
      return item is map &&
             item.keys().hasOnly(['id', 'name', 'type', 'size', 'dataUrl', 'isImage', 'width', 'height']) &&
             item.keys().hasAll(['id', 'name', 'type', 'size', 'dataUrl', 'isImage']) &&
             item.id is string && item.id.size() > 0 && item.id.size() <= 128 &&
             item.name is string && item.name.size() > 0 && item.name.size() <= 255 &&
             item.type is string && item.type.size() <= 128 &&
             item.size is number && item.size >= 0 && item.size <= 716800 &&
             item.dataUrl is string &&
             item.dataUrl.size() >= 5 &&
             item.dataUrl.size() <= 750000 &&
             item.dataUrl[0:5] == 'data:' &&
             item.isImage is bool &&
             isValidOptionalDimension(item, 'width') &&
             isValidOptionalDimension(item, 'height');
    }

    // Validate attachments list (up to 4 attachment maps) without unsupported loops
    function isValidAttachmentsList(attachments) {
      return attachments is list &&
             attachments.size() <= 4 &&
             (attachments.size() < 1 || isValidAttachmentItem(attachments[0])) &&
             (attachments.size() < 2 || isValidAttachmentItem(attachments[1])) &&
             (attachments.size() < 3 || isValidAttachmentItem(attachments[2])) &&
             (attachments.size() < 4 || isValidAttachmentItem(attachments[3]));
    }

    // ===============================================================
    // Domain Validators (Used in BOTH create and update)
    // ===============================================================

    function isValidMood(mood) {
      return mood is string &&
             mood in [
               'radiant', 'calm', 'neutral', 'weary', 'tough',
               'great', 'good', 'low'
             ];
    }

    function isValidEntry(data, dateKey) {
      return data.keys().hasOnly([
               'dateKey', 'title', 'mood', 'highlight', 'summary',
               'goals', 'tags', 'spendings', 'attachments', 'createdAt', 'updatedAt'
             ]) &&
             data.keys().hasAll(['dateKey']) &&
             data.dateKey is string &&
             isValidDateKey(data.dateKey) &&
             data.dateKey == dateKey &&
             isValidOptionalString(data, 'title', 0, 120) &&
             (!('mood' in data) || isValidMood(data.mood)) &&
             isValidOptionalString(data, 'highlight', 0, 140) &&
             isValidOptionalString(data, 'summary', 0, 50000) &&
             (!('goals' in data) || isValidGoalsList(data.goals)) &&
             (!('tags' in data) || isValidTagsList(data.tags)) &&
             (!('spendings' in data) || isValidSpendingsList(data.spendings)) &&
             (!('attachments' in data) || isValidAttachmentsList(data.attachments)) &&
             isValidOptionalEpochMs(data, 'createdAt') &&
             isValidOptionalEpochMs(data, 'updatedAt');
    }

    function isValidPreferences(data) {
      return data.keys().hasOnly(['theme', 'palette']) &&
             data.keys().size() > 0 &&
             (!('theme' in data) || (data.theme is string && data.theme in ['dark', 'light'])) &&
             (!('palette' in data) || (data.palette is string && data.palette in [
               'obsidian-champagne',
               'velvet-rose',
               'botanical-sage',
               'kiln-ochre',
               'plum-apricot'
             ]));
    }

    // ===============================================================
    // Collection Rules
    // ===============================================================

    match /artifacts/daily-summary-app/users/{userId} {

      // Daily journal entries keyed by YYYY-MM-DD
      match /entries/{dateKey} {
        allow read: if isOwner(userId);
        allow create: if isOwner(userId) &&
                         isValidDateKey(dateKey) &&
                         isValidEntry(request.resource.data, dateKey);
        allow update: if isOwner(userId) &&
                         isValidDateKey(dateKey) &&
                         isValidEntry(request.resource.data, dateKey);
        allow delete: if isOwner(userId);
      }

      // User UI preferences (theme and color palette)
      match /preferences/ui {
        allow read: if isOwner(userId);
        allow create: if isOwner(userId) && isValidPreferences(request.resource.data);
        allow update: if isOwner(userId) && isValidPreferences(request.resource.data);
        allow delete: if isOwner(userId);
      }
    }

    // Strict default-deny on all other paths
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

## Setup & Deployment Guide

### 1. Firebase Backend Setup
1. This repo is already connected to Firebase project **`memoir-dd661`** (`CUSTOM_CLOUD_CONFIG` is configured in `index.html`).
2. Rules & Auth can be deployed anytime with: `npx -y firebase-tools@latest deploy --only firestore,auth --project memoir-dd661`.
3. Under **Authentication → Sign-in method** in the [Firebase Console](https://console.firebase.google.com/project/memoir-dd661/authentication/providers), verify **Google** and **Email/Password** are enabled.
4. Under **Firestore Database**, the `(default)` database is hosted in **`asia-south1`** (Mumbai) with `firestore.rules` published.
5. Under **Authentication → Settings → Authorized domains**, ensure `manthan1816.github.io` is listed *(do **not** include `https://` or `/MEMOIR/`)*.

### 2. GitHub Pages Setup
1. Push this repo to `https://github.com/Manthan1816/MEMOIR` on branch `main`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, branch **`main`**, folder **`/ (root)`**, then click **Save**.
4. Your site will be live at `https://manthan1816.github.io/MEMOIR/`.

### 3. Android APK (Automated Signed Build via GitHub Actions)
Every push to `index.html`, `icons/**`, or `android-config/**` automatically builds a **signed Capacitor Android APK** (`com.manthan.memoir`, native Google Sign-In, status-bar/cutout safe-area insets) in GitHub Actions:
1. Open the **[Actions tab](https://github.com/Manthan1816/MEMOIR/actions)** on GitHub.
2. Click the latest green **Build Android APK** run.
3. Under **Artifacts**, download **`Memoir-Android-APK`**, unzip it, and install `Memoir.apk` on your Android phone.

*(A standalone Play Store–ready Privacy Policy is published at `https://manthan1816.github.io/MEMOIR/privacy.html`.)*

## Privacy Note

Firebase Web `apiKey` values identify your Firebase project publicly in client-side code — they are not secret passwords. Access to your journal entries is enforced strictly by **Firebase Authentication** and **Cloud Firestore Security Rules**. Keep regular `.json` backups if you enable a local PIN lock, since browser PIN locks have no server-side reset.
