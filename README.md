# Login Page with Firebase Authentication

A login and registration page in plain HTML, CSS and JavaScript that uses Firebase for the accounts.

**Tech:** HTML, CSS, JavaScript (ES modules), Firebase Authentication, Cloud Firestore, Firebase App Check

## Features

- Register with email and password; the new user is also saved in a `users` collection in Firestore
- Log in and see a welcome page with your name, then log out
- The page switches between the login form, the registration form and the welcome page without reloading
- `onAuthStateChanged` keeps you logged in after a refresh
- Firebase App Check with reCAPTCHA v3, so only this site can call the Firebase project

## How it works

`script.js` loads the Firebase SDK from Google's CDN as ES modules, starts the app with the project's web
config and wires the forms to `createUserWithEmailAndPassword`, `signInWithEmailAndPassword` and
`signOut`. Firebase web config values are public by design; access is controlled by Firebase security
rules and App Check.

## How to run

Serve the folder with any static server, for example:

```bash
python -m http.server 8000
```

Then open http://localhost:8000. To use your own Firebase project, replace `firebaseConfig` and the
reCAPTCHA site key in `script.js`, and enable Email/Password sign-in in the Firebase console.
