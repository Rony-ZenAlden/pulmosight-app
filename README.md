# 🫁 PulmoSight — Android App

**AI-assisted chest X-ray screening, with every clinical report reviewed and signed by a doctor.**

This repository hosts the **official signed Android APK** for PulmoSight. It contains **no source code** — only the compiled, signed application, published here as a download.

## ⚠️ Please read before installing

PulmoSight is a **clinical decision-support tool, not a medical device, and not a substitute for a doctor.** The instant "AI self-check" is a screening aid only — its results are **not a diagnosis** and are clearly marked as not doctor-reviewed. Only a report that a licensed clinician has reviewed and signed is a medical report. **If you have urgent symptoms, contact a doctor or emergency services — do not wait for an app.**

## 📥 Download

➡️ **[Download the latest release](../../releases/latest)**

Android 8.0 or newer. Because this app is installed outside the Play Store, Android will warn you it is from an "unknown source" — that warning is expected and is not a sign anything is wrong. Verify the checksum below if you want to be certain of what you installed.

## 📲 Install

1. Download the `.apk` from the [latest release](../../releases/latest) onto the phone you want the app on.
2. Open the downloaded file. Android will ask permission to install from this source — allow it.
3. Install, then open **PulmoSight**.
4. **Patients:** create an account, or use the AI self-check with no account at all. **Doctors:** sign in with the credentials your administrator issued.

## 🔐 Verify what you downloaded

This is a medical app — don't just take our word for it. Two fingerprints tell a genuine build from a tampered one:

**1. File checksum** (run `shasum -a 256 <file>` or `sha256sum <file>`):
```
a28877a1e0c86d855b35642ef211650188ef718f7f866bf2f7adadd7b729d539   (v1.1.0)
```

**2. Signing certificate** — Android refuses any update **not** signed by this key, so a genuine PulmoSight cannot be silently replaced:
```
SHA-256: 8A:21:D9:96:25:97:5B:A3:D9:E2:44:6D:35:FC:68:47:AC:99:65:A2:2B:1B:75:C5:8B:82:78:12:3D:E1:0C:7A
```

## 🍎 iPhone / iOS

There is no iOS download, and this isn't an oversight — Apple only allows apps to be installed through the App Store or TestFlight, so an iOS app cannot be distributed from a download link the way an Android APK can. An iOS release is planned via TestFlight.

## 🔒 Your data

X-rays and reports are private. Images are served only over authenticated, expiring links; the app can be locked with your fingerprint or face; your on-device self-check history is **encrypted**; and reports are delivered to you over Telegram only after you link your account and explicitly consent.

---

*The PulmoSight source code is proprietary and is not published. This repository distributes the compiled application only.*
