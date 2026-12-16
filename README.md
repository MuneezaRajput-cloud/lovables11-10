# Little Letters — shareable-link edition

Write a letter, add an optional photo, create a unique link, and send it. The recipient opens the link and taps an animated envelope.

## Setup (one-time)
1. Create a project at https://console.firebase.google.com/
2. Project settings → General → Your apps → Add app → Web. Copy the web config.
3. Paste `apiKey`, `authDomain`, `projectId`, and `appId` into `firebase-config.js`. Never paste a service-account/private key.
4. In Firebase, create a **Cloud Firestore** database.
5. Open Firestore → Rules, replace the rules with the contents of `firestore.rules`, and click Publish.

The photo is compressed in the browser and stored inside the Firestore document; this template does not need a Storage bucket.

## Publish on GitHub Pages
1. Create a public GitHub repository, e.g. `little-letter`.
2. Upload `index.html`, `style.css`, `script.js`, `firebase-config.js`, and `firestore.rules` to the repository root.
3. Repository Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
4. Wait for GitHub Pages to publish and open the URL shown there.

## Send a letter
1. Open the published website.
2. Fill in the names and message, choose a theme, and optionally add a photo.
3. Click **Create my letter link** and then **Copy**.
4. Send that URL on WhatsApp. The recipient opens it and taps the envelope.

## Privacy and limits
- Anyone with a letter URL can read that letter. The generated ID is hard to guess, but this is not password protection. Do not include sensitive/private information.
- Firestore rules allow reading a single known document, not listing the collection; public creation is enabled for this simple personal project.
- Firestore has a 1 MiB document limit; the photo is resized/compressed to fit below it.
- Firebase has free-plan usage limits. Check your Firebase console for current quotas and billing.
- No sign-in, owner dashboard, or delete feature is included.
