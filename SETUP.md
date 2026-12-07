# Turning on GOOP MODE sync

About 10 minutes, once. Until it's done the site still works, but each phone only sees its own data.

## 1. Let the two of you sign in
1. Go to https://console.firebase.google.com and open **goop-mode-75869**.
2. Open **Authentication** (click **Get started** if it asks).
3. **Sign-in method** tab > **Google** > turn on **Enable** > pick a support email > **Save**.
4. **Settings** tab > **Authorized domains** > **Add domain**. Enter your site's address without `https://` or anything after the slash, such as `yourname.github.io`.

## 2. Lock the database to your two emails
1. Open **Realtime Database** (not Firestore). If it offers **Create database**, create it and choose **locked mode**.
2. Open the **Rules** tab, replace everything with the text below, and swap in your two Google emails, in lowercase. Each one appears twice.
3. Click **Publish**.

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "goop2": {
      ".read": "auth != null && auth.token.email_verified == true && (auth.token.email == 'LUCY@gmail.com' || auth.token.email == 'HARRY@gmail.com')",
      ".write": "auth != null && auth.token.email_verified == true && (auth.token.email == 'LUCY@gmail.com' || auth.token.email == 'HARRY@gmail.com')"
    }
  }
}
```

This replaces the old rules. If the old site ever stored anything there, it stays in the database under `goop`, but only you can see it, in the console.

## 3. Add the one missing setting
1. In Firebase: gear icon > **Project settings** > **General** > **Your apps**. Copy the `apiKey` value (it starts with `AIza`).
2. Paste it into `firebase-config.js` in place of `PASTE-YOUR-API-KEY-HERE`. Keep the quotes.
3. While you're there, check that `databaseURL` matches the address at the top of your Realtime Database page.

The key is fine to have on GitHub. The rules in step 2 are what keep other people out.

## 4. Put it on GitHub
Upload `index.html` and `firebase-config.js` to your repo, replacing the old `index.html`. Leave the five PNGs where they are. Give it a minute or two, then refresh.

## 5. Both sign in
Open the site, pick who you are, tap the status under GOOP MODE, and choose **Sign in with Google**. The dot turns green. Use Safari or Chrome, not a browser inside another app.

## If something's off
| It says | Fix |
|---|---|
| Firebase doesn't know this web address yet | Step 1.4 |
| This account isn't on the list | The email in the rules doesn't match the one you signed in with (step 2) |
| Saved on this device only | The key isn't in `firebase-config.js`, or that file wasn't uploaded (steps 3 and 4) |
| Connecting… and never turns green | `databaseURL` doesn't match (step 3.3) |
