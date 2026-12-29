# Memoir

A quiet, single-file daily journaling web app with real-time cloud sync, Google & Email/Password sign-in, optional PIN lock with AES-GCM local vault encryption, and zero build step.

**Live site (GitHub Pages):** `https://manthan1816.github.io/MEMOIR/`

## Features

- **5 curated 60-30-10 dark/light color palettes** — Black & Gold, Dark Cocoa & Rose, Dark Forest & Green, Charcoal & Amber, and Dark Plum & Peach (with synced theme/palette preferences).
- **Silent auto-save & manual save** — daily headline, mood selector, highlight of the day, up to 3 daily goals, reflection ideas, quick layouts, tags, and `Ctrl/Cmd + S`.
- **Grammar Fixer** — checks spelling & grammar via LanguageTool with an offline rule-based fallback, side-by-side preview, and one-click undo.
- **File & photo attachments** — drag & drop or pick up to 4 files/day with automatic image compression, lightbox preview, and download (cloud-budgeted to 700 KB/day).
- **Streak, points, ranks & stats heatmap** — 7-level rank ladder, streak milestones, 16-week clickable activity heatmap, mood breakdown, and top tags.
- **Privacy & local security** — 4–6 digit salted SHA-256 PIN lock, auto-lock on tab switch / 5-min idle, and optional AES-GCM-256 encrypted `localStorage` vault.
- **Backup & restore** — export as Markdown (`.md`) or JSON (`.json`), and restore from JSON backups on any device.
- **Cloud Sync (Firebase)** — Google Sign-In & Email/Password auth (with password reset) + real-time two-way Firestore sync across devices.

## Firestore Data Paths

- Entries: `/artifacts/daily-summary-app/users/{userId}/entries/{dateKey}` (`YYYY-MM-DD`)
- UI Preferences: `/artifacts/daily-summary-app/users/{userId}/preferences/ui`

## Firestore Security Rules

The exact rules used by this project are stored in [`firestore.rules`](./firestore.rules). Every path is locked down with strict default-deny so only the signed-in owner (`request.auth.uid == userId`) can read, create, update, or delete their own entries and UI preferences, with schema validation and size limits:

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    function isAuthenticated() {
      return request.auth != null;
    }

    function isOwner(userId) {
      return isAuthenticated() && request.auth.uid == userId;
    }

    function isValidDateKey(dateKey) {
      return dateKey is string &&
             dateKey.matches('^\\d{4}-\\d{2}-\\d{2}$');
    }

    function isValidOptionalString(data, field, minLen, maxLen) {
      return !(field in data) ||
             (data[field] is string &&
              data[field].size() >= minLen &&
              data[field].size() <= maxLen);
    }

    function isValidOptionalEpochMs(data, field) {
      return !(field in data) ||
             (data[field] is number &&
              data[field] > 0 &&
              data[field] <= 9999999999999);
    }

    function isValidOptionalDimension(item, field) {
      return !(field in item) ||
             item[field] == null ||
             (item[field] is number &&
              item[field] >= 0 &&
              item[field] <= 20000);
    }

    function isValidGoalItem(item) {
      return item is map &&
             item.keys().hasOnly(['id', 'text', 'done']) &&
             item.keys().hasAll(['id', 'text', 'done']) &&
             item.id is string && item.id.size() > 0 && item.id.size() <= 128 &&
             item.text is string && item.text.size() <= 90 &&
             item.done is bool;
    }

    function isValidGoalsList(goals) {
      return goals is list &&
             goals.size() <= 3 &&
             (goals.size() < 1 || isValidGoalItem(goals[0])) &&
             (goals.size() < 2 || isValidGoalItem(goals[1])) &&
             (goals.size() < 3 || isValidGoalItem(goals[2]));
    }

    function isValidTagAt(tags, idx) {
      return tags.size() <= idx ||
             (tags[idx] is string && tags[idx].size() <= 60);
    }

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

    function isValidAttachmentsList(attachments) {
      return attachments is list &&
             attachments.size() <= 4 &&
             (attachments.size() < 1 || isValidAttachmentItem(attachments[0])) &&
             (attachments.size() < 2 || isValidAttachmentItem(attachments[1])) &&
             (attachments.size() < 3 || isValidAttachmentItem(attachments[2])) &&
             (attachments.size() < 4 || isValidAttachmentItem(attachments[3]));
    }

    function isValidMood(mood) {
      return mood is string &&
             mood in ['radiant', 'calm', 'neutral', 'weary', 'tough', 'great', 'good', 'low'];
    }

    function isValidEntry(data, dateKey) {
      return data.keys().hasOnly([
               'dateKey', 'title', 'mood', 'highlight', 'summary',
               'goals', 'tags', 'attachments', 'createdAt', 'updatedAt'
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

    match /artifacts/daily-summary-app/users/{userId} {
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

      match /preferences/ui {
        allow read: if isOwner(userId);
        allow create: if isOwner(userId) && isValidPreferences(request.resource.data);
        allow update: if isOwner(userId) && isValidPreferences(request.resource.data);
        allow delete: if isOwner(userId);
      }
    }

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

### 3. Android APK (via PWABuilder — Free, No Android Studio)
Memoir is an installable **Progressive Web App (PWA)** with `manifest.json`, `sw.js`, PNG app icons (`192×192`, `512×512`, maskable), and `.nojekyll` ready for `.well-known/assetlinks.json`.
1. Open [PWABuilder.com](https://www.pwabuilder.com/) and paste `https://manthan1816.github.io/MEMOIR/`.
2. Click **Package for stores → Android → Generate Package** (choose **Other Android** / **Signed APK** options).
3. Download the zip, unzip it, and install the `.apk` on your Android phone. **Google Sign-In works out of the box.**
4. *(Optional — remove the browser bar)*: Copy `assetlinks.json` from the PWABuilder zip into `.well-known/assetlinks.json` in this repo and push to `main` (`.nojekyll` is already included so GitHub Pages serves it).

## Privacy Note

Firebase Web `apiKey` values identify your Firebase project publicly in client-side code — they are not secret passwords. Access to your journal entries is enforced strictly by **Firebase Authentication** and **Cloud Firestore Security Rules**. Keep regular `.json` backups if you enable a local PIN lock, since browser PIN locks have no server-side reset.
