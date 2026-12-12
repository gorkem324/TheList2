# The List: how to publish it

This folder is the whole app. It runs without Claude, works offline once it has loaded, and can be installed like an app.

Files:
- `index.html`: the app
- `data.js`: all the bars and write-ups (edit this to update the guide)
- `manifest.webmanifest`, `sw.js`, `icons/`: what makes it installable and offline

## Step 1. Put it online (free, about 5 minutes)

1. Go to app.netlify.com/drop and sign up for free.
2. Drag this whole folder onto the page.
3. You get a link like `https://something.netlify.app`. In Site settings you can rename it, for example `thelist-bars.netlify.app`, or connect your own domain later.

At this point it already works as an app. People open the link and choose **Install** (Chrome or Edge on a laptop) or **Add to Home screen** (Android).

## Step 2. Microsoft Store (Windows laptops), free

1. Create a free individual developer account at storedeveloper.microsoft.com. You need a Microsoft account, an ID and a selfie for verification.
2. In Partner Center, create a new app and reserve the name, for example "The List Cocktail Guide".
3. Go to pwabuilder.com, paste your Netlify link and click **Package for stores**, then **Windows**.
4. Copy the Package ID, Publisher ID and Publisher display name from Partner Center (Product identity page) into PWABuilder. Download the package.
5. In Partner Center, upload the `.msixbundle` file, add screenshots and a short description, and submit. Review usually takes a few days.

## Step 3. Google Play (Android), 25 USD once

1. Create a Google Play developer account at play.google.com/console (25 USD one-time fee, ID verification).
2. On pwabuilder.com, choose **Android** and generate the package. You get:
   - an `.aab` file (the app you upload)
   - a signing key file and its passwords. **Keep these safe forever.** You need them for every update.
   - an `assetlinks.json` file
3. Create a folder called `.well-known` inside this folder, put `assetlinks.json` in it, and drag the folder onto Netlify again. Without this, the Android app shows a browser address bar at the top.
4. In Play Console, create the app and upload the `.aab`.
5. Google asks for a privacy policy link. A short page saying the app collects no personal data works, because favourites and visited marks stay on the user's phone.
6. New personal accounts must usually run a closed test with at least 12 testers for 14 days before going public. Check the current rule in Play Console when you sign up.

## Updating the guide later

1. Change the text in `data.js` (or ask Claude for a fresh export from the team version).
2. Open `sw.js` and change `the-list-v1` to `the-list-v2` (then v3, and so on).
3. Drag the folder onto Netlify again.

The store apps load your website, so they update by themselves. You don't need to resubmit them for content changes.
