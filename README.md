# 📘 Firebase Setup Guide + Secure Environment Variables

This note explains your Firebase configuration, how to secure your credentials using `.env.local`, and how Vite loads environment variables.

---

# 🔐 Firebase Setup & Environment Variables

## **1. Your Firebase Initialization Code (Explanation)**

```js
import { initializeApp } from "firebase/app";

const firebaseConfig = {
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
  projectId: import.meta.env.VITE_FIREBASE_PROJECT_ID,
  storageBucket: import.meta.env.VITE_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: import.meta.env.VITE_FIREBASE_MESSAGING_SENDER_ID,
  appId: import.meta.env.VITE_FIREBASE_APP_ID,
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);

export default app;
```

### ✔ Explanation

* Firebase requires keys (API key, domain, project ID, etc.).
* Instead of putting keys directly in your code, Vite allows you to load them from `.env`.
* Every variable must start with **VITE_** or Vite will not expose it to the frontend.

---

## **2. Create `.env.local` to Secure Firebase Credentials**

Create a file in your project root:

```
.env.local
```

### Add your Firebase environment variables inside:

```env
VITE_FIREBASE_API_KEY=AIzaSyC6utz_eFX05NaoQUpALmPn1z0rCDU6_iE
VITE_FIREBASE_AUTH_DOMAIN=ankur-48a58.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=ankur-48a58
VITE_FIREBASE_STORAGE_BUCKET=ankur-48a58.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=749073347715
VITE_FIREBASE_APP_ID=1:749073347715:web:8f1bcbe21b39b2ffbe57b6
```

---

## **3. Add `.env.local` to `.gitignore`**

To prevent uploading your Firebase keys to GitHub:

```
# Environment variables
.env
.env.local
```

---

## **4. How Vite Uses These Variables**

You access your variables like this:

```js
import.meta.env.VITE_FIREBASE_API_KEY
```

✔ Works only if the variable starts with `VITE_`
✔ Automatically loaded by Vite from `.env`, `.env.local`, `.env.development`, etc.
✔ Secure because the file is not committed to Git.

---

# 🎉 Summary

You now have:

✔ Firebase configured using environment variables
✔ `.env.local` file created
✔ `.gitignore` secured
✔ Safe and clean Firebase setup with Vite
