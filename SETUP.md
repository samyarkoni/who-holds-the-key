# Who Holds the Key: putting it online (about 10 minutes)

You need two free things: a **Firebase** database, so every phone sees the same round, and **GitHub Pages**, which gives the site a public address. You only change one spot in `index.html`.

## 1. Create the Firebase project
1. Go to https://console.firebase.google.com and click **Create a project**. Any name works, for example `who-holds-the-key`. Turn Google Analytics off.
2. In the left menu, open **Build → Realtime Database** and click **Create database**. Pick a United States location, choose **Start in locked mode**, then click **Enable**.

## 2. Set the database rules
In the Realtime Database, open the **Rules** tab, replace everything with the rules below, and click **Publish**:

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "rooms": {
      "$room": { ".read": true, ".write": true }
    }
  }
}
```

These rules let anyone with a room code join a game. That is fine for a class demo. You can delete the project after the symposium.

## 3. Copy the config into the page
1. Click the gear icon (**Project settings**) and scroll to **Your apps**. Click the web icon `</>`, give it any nickname, and leave Firebase Hosting unchecked. Click **Register app**.
2. Firebase shows a block that starts with `const firebaseConfig = {`. Copy everything inside the braces. Check that it includes a `databaseURL` line. If it doesn't, you created the app before the database: reload the settings page and copy it again.
3. Open `index.html` in any text editor. Near the top of the last `<script>` block, find:

   ```js
   const FIREBASE_CONFIG = {
   };
   ```

   and paste the lines between the braces, so it looks like:

   ```js
   const FIREBASE_CONFIG = {
     apiKey: "AIza...",
     authDomain: "who-holds-the-key.firebaseapp.com",
     databaseURL: "https://who-holds-the-key-default-rtdb.firebaseio.com",
     projectId: "who-holds-the-key",
     storageBucket: "...",
     messagingSenderId: "...",
     appId: "..."
   };
   ```

   This config isn't a password: Firebase web configs are meant to be public.

## 4. Put it on GitHub Pages
1. On GitHub, create a new **public** repository, for example `who-holds-the-key`.
2. Click **Add file → Upload files**, drop in `index.html`, and commit.
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/who-holds-the-key/`.

## 5. Run it in class
1. On your laptop (connected to the projector), open the site, choose **Projector**, and click **Start the session**. You get a 4-letter room code.
2. Click **Demo** in the bottom bar. It shows the QR code and room code. Do this while you're setting up, before your 3 minutes start, so people have time to join. Then click back to **Question**.
3. Classmates scan the QR code and tap their team. The device counts on the projector show who has joined.
4. Run a practice round with a friend's phone the day before.

If the status chip in the top-right says **Test mode**, the config in step 3 wasn't picked up.

Settings (on the projector) let you change the three orders, the countdown (default 35 s), the Bombe test time (2 s), when the crib appears (15 s), and the Enigma-style rotor.
