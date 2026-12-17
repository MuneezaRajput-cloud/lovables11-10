# Little Letter Studio — customizable shareable letter

## What's included
- Customizable cover: heading, kicker, button text, colours, fonts, envelope colour/seal, decorations and optional background photo.
- Animated envelope preview and recipient opening animation.
- Multi-page scrapbook: starts with four editable pages (letter, memories, things you love, surprise ending); add/remove pages up to eight.
- Each page has its own title, text, photos, emoji stickers, sticky notes and layout.
- Drag items around the page; resize from the corner; rotate or delete selected items.
- Undo/redo for scrapbook changes.
- Music corner: song title, artist, a song URL, dedication and player styling. Recipient taps "Play our song" to open the link; no autoplay.
- Shareable URL backed by Firebase Firestore.

## Firebase setup
1. Create a project at https://console.firebase.google.com/
2. Project settings → General → Your apps → Add app → Web app. Copy the web config.
3. Paste `apiKey`, `authDomain`, `projectId`, and `appId` into `firebase-config.js`.
4. In Firebase, create a **Cloud Firestore** database.
5. Open Firestore → Rules, paste `firestore.rules`, and click Publish.

Do not paste a service-account/private key into the website. The Firebase web config is intended for client-side use; Firestore rules are essential.

## GitHub Pages
1. Create a public repository, e.g. `little-letter-studio`.
2. Upload `index.html`, `style.css`, `script.js`, `firebase-config.js`, and `firestore.rules` to the repository root.
3. Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
4. Wait for the Pages URL, then open it.

## Use
1. Open your GitHub Pages site and click Create your letter.
2. Customize Cover, Inside, and Music tabs. In Inside, select a page, edit its title/text, add or remove pages, and decorate each page separately.
3. Click Create shareable link and copy the generated URL.
4. Send the link to the recipient. They open the envelope, read pages one by one, and reach a final surprise message.

## Important notes
- Anyone with the exact link can read the letter. This is link-based privacy, not password protection.
- Public creation is enabled for this personal project. The Firestore rules prevent listing all letters and prevent updating/deleting them from this site, but they do not authenticate who creates a letter.
- Images are embedded in the saved Firestore document. Firestore Standard documents have a 1 MiB maximum, so keep the number/size of uploaded photos modest. If you want many high-resolution images, move image storage to a separate storage service and save only URLs in Firestore.
- Firebase has free usage quotas, not unlimited usage. Monitor your Firebase usage and pricing.
- Music is a link-out player: the recipient chooses to open the song in the music service. Autoplay and direct streaming are not included.
