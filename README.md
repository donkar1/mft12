# Happy 12th Wedding Anniversary, Gurudev and Guruma

A celebration website for the 12th wedding anniversary of Gurudev and Guruma and twelve years of MFT Astrology, in English, हिन्दी and ଓଡ଼ିଆ.

## Put it online with GitHub Pages

1. Open this repository on GitHub, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
3. After a minute the site is live at **https://donkar1.github.io/mft12/**.

Share links that open in a language: add `#hindi` or `#odia` to the end of the address.

## Edit the details

Open `index.html` and find `const CONFIG` near the top of the script:

| Setting | What it does |
| --- | --- |
| `date` | Celebration day, e.g. `"2026-12-14"`: shows the date, a countdown before it, and a gold ribbon with fireworks on the day |
| `wedding` | Wedding day, e.g. `"2014-12-14"` |
| `siteUrl` | The site's public address, used by the WhatsApp and Copy link buttons |
| `whatsapp` | Optional WhatsApp number with country code (digits only): blessings are sent straight to it |
| `firebase` | Optional free shared database for the blessing wall and diya count (see below) |
| `photos` | Photos of Gurudev, Guruma and the memories gallery, from the `photos` folder |

## Blessings and diyas on GitHub Pages

GitHub Pages only serves files, so it has no database of its own.

- **Without a database** (as it is now), each visitor's blessings and lit diya are saved in their own browser and stay after a refresh, but other visitors don't see them. Blessings also open in WhatsApp, ready to send.
- **With a free Firebase database**, the blessing wall and the diya count are shared: everyone sees every blessing and the diya count grows for everyone.

### Turn on the shared blessing wall (about 5 minutes, free)

1. Go to https://console.firebase.google.com and sign in with a Google account. Click **Create a project**, name it (for example `mft12`), and finish. Google Analytics is not needed.
2. In the left menu open **Build → Firestore Database → Create database**. Pick a location near you (for example `asia-south1`, Mumbai), choose **Start in production mode**, then **Create**.
3. Open the **Rules** tab, replace everything with the rules below, and click **Publish**.
4. Click the gear icon → **Project settings**. Under **Your apps**, click the web icon `</>`, give it any nickname and click **Register app**. You'll see a `firebaseConfig` with an `apiKey` and a `projectId`.
5. In `index.html`, find `firebase:` in `CONFIG` and paste those two values:

   ```js
   firebase: {
     projectId: "mft12-xxxxx",
     apiKey: "AIza..."
   },
   ```

   Commit the change. The apiKey only identifies the project; the rules below decide what visitors may do, so it is safe on a public site.

Rules (visitors can read and add blessings and diyas, but nobody can change or delete them from the website; you can delete anything from the Firebase console):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /wishes/{id} {
      allow read: if true;
      allow create: if request.resource.data.keys().hasOnly(['name', 'city', 'msg', 'come', 't'])
        && request.resource.data.name is string && request.resource.data.name.size() > 0 && request.resource.data.name.size() <= 60
        && request.resource.data.city is string && request.resource.data.city.size() <= 40
        && request.resource.data.msg is string && request.resource.data.msg.size() > 0 && request.resource.data.msg.size() <= 500
        && request.resource.data.come is bool
        && request.resource.data.t is int;
      allow update, delete: if false;
    }
    match /diyas/{id} {
      allow read: if true;
      allow create: if request.resource.data.keys().hasOnly(['t']) && request.resource.data.t is int;
      allow update, delete: if false;
    }
  }
}
```

To remove an unwanted blessing, open **Firestore Database → Data → wishes**, select it and delete it.

## Photos

Photos come from the `photos` folder (see `photos/README.md`).
