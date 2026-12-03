# Goodluck Tailor PWA

This repository contains the static PWA version of the Goodluck Tailor website.

## Publish with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then press **Save**.
4. Wait for GitHub Pages to publish the site. The URL will be shown on this page.

## Offline use
- Open the published website once while online so the app shell and external libraries can be cached.
- On Android Chrome, use **⋮ → Add to Home screen** or **Install app**.
- The website shell can then open offline.
- A Tailor Master who has logged in on this same device before can reopen the offline Master dashboard. Explicitly logging out clears that offline session.
- New offline measurement records are stored on this device and marked pending. They sync to Firebase after the device is online and the Master logs in again.
- Photo uploads, Firebase login, WhatsApp, PDF generation and cloud changes require an internet connection.

The Firebase project and existing website UI/features are retained. This is a static conversion of the Blogger theme; check the deployed page and Firebase security rules before relying on it for live customer data.
