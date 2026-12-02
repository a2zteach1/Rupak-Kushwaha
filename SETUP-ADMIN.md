# Admin panel setup (one time, ~5 minutes)

Open **https://console.firebase.google.com → project `rupak-kushwaha`**.

## 1. Enable Email/Password login
Build → **Authentication** → Get started → **Sign-in method** → enable **Email/Password**.

## 2. Create your admin user
Authentication → **Users** → **Add user**
- Email: `rupakkushwaha144@gmail.com`
- Password: choose a strong password

## 3. Allow your domain
Authentication → **Settings** → **Authorized domains** → **Add domain**:
- `rupakkushwaha.com.np`
- `www.rupakkushwaha.com.np`

(Without this, login fails on your real domain.)

## 4. Create the database
Build → **Firestore Database** → Create database → pick a location → start in **production mode**.

## 5. Publish these security rules
Firestore Database → **Rules** → replace everything with this → **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function isAdmin() {
      return request.auth != null
          && request.auth.token.email == "rupakkushwaha144@gmail.com";
    }

    // Everyone can read what the website shows; only you can change it
    match /apps/{id}      { allow read: if true; allow write: if isAdmin(); }
    match /downloads/{id} { allow read: if true; allow write: if isAdmin(); }
    match /settings/{id}  { allow read: if true; allow write: if isAdmin(); }

    // Everything else is locked
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

Only your email can add, edit or delete. Visitors can only read.

> **Updating from the earlier version?** Replace your old rules with these — the new `settings` rule is required for Social & Contact to save.

## 6. Upload the files
Upload `admin.html`, `index.html` and `download.html` (plus the other files) to your host.
Open **https://www.rupakkushwaha.com.np/admin**, log in, and add your apps and files. Open **Social & Contact**, check the pre-filled details, and click **Save Changes**.

## How it behaves
- The website has no hardcoded apps, downloads, social links or contact details. It shows only what you save in `/admin`.
- Empty social/contact fields are hidden from the site.
- If nothing has been added yet, the pages show an empty message.
