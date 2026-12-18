<p align="center">
  <img src="assets/ga-logo.png" alt="General Alliance" width="96" />
</p>

<h1 align="center">GA Mobile — Android releases</h1>

<p align="center">
  The official Android app for <b>General Alliance Insurance Limited</b> staff.<br />
  Approvals, tasks, claims and messages on your phone, with notifications the moment something needs you.
</p>

<p align="center">
  <a href="https://app.generalalliancemw.com/get-app"><b>Get the app</b></a> ·
  <a href="../../releases/latest">Latest release</a> ·
  <a href="https://app.generalalliancemw.com">Open the system on the web</a>
</p>

---

## Who this is for

GA Mobile is for General Alliance employees who already have an account on the GA Insurance Management System. You sign in with the same work email and password you use on the web, and you see exactly what your role sees there.

If you don't work at General Alliance, this app isn't for you: it shows nothing without a GA account.

## Installing the app

The easiest way is the download page: **[app.generalalliancemw.com/get-app](https://app.generalalliancemw.com/get-app)**. On a computer it shows a QR code you can scan with your phone.

To install from here instead:

1. On your Android phone, open the **[latest release](../../releases/latest)**.
2. Under **Assets**, tap the file ending in **`.apk`** (for example `GA-Mobile-1.0.0.apk`). Wi-Fi is best, as it's a large file.
3. Open the downloaded file. If Android asks, allow your browser to **install unknown apps**. This is normal for apps that aren't on the Play Store.
4. Tap **Install**, open **GA Mobile** and sign in with your work email and password.
5. Allow notifications, and turn on fingerprint unlock when the app offers it.

> **iPhone and iPad:** there's no iOS app yet. Open [app.generalalliancemw.com](https://app.generalalliancemw.com) in Safari and choose **Share → Add to Home Screen**.

## Updates

- **Small fixes arrive on their own.** The app downloads them in the background and applies them the next time it opens.
- **New versions need a new download.** When one is published, the app tells you and links to it. Install it over the old one; you stay signed in.
- A version marked **required** has to be installed before the app can be used again. These are kept for security fixes.

## Staying safe

- Only install GA Mobile from **this repository's releases** or from **app.generalalliancemw.com/get-app**. Don't install copies sent by email, WhatsApp or other websites.
- Each release lists the file's SHA-256 checksum, so IT can confirm a file is genuine.
- The app keeps your sign-in in the phone's secure storage and can be locked with your fingerprint. If you lose your phone, **tell IT straight away**.
- To report a security problem, contact General Alliance IT directly. Please don't open a public issue.

## Requirements

- Android 7.0 or newer.
- An active General Alliance account. Two-step sign-in works the same way as on the web.

## Help

For sign-in problems, access to features, or anything that doesn't look right, contact the **General Alliance IT department**. This repository only hosts the installable files; it isn't monitored for support requests.

---

<details>
<summary><b>For maintainers: publishing a release</b></summary>

<br />

1. Raise the app version, then build the APK with the `production-apk` profile.
2. Create a release here tagged **`vX.Y.Z`** (for example `v1.1.0`, or `v1.1.0+2` to include the build number).
   - Title: `GA Mobile X.Y.Z`
   - Attach the APK, named `GA-Mobile-X.Y.Z.apk`
   - Notes: a short, plain-language "What's new" list, then the file's SHA-256 checksum
3. In the GA system, go to **Settings → Mobile App → Pick from GitHub**, choose the release and publish it. Until it's published there, the app and the download page won't offer it.
4. To withdraw a release, hide it in Settings → Mobile App. Deleting the GitHub release alone breaks the download link for anyone who hasn't updated yet.

Small changes that don't touch native code ship as over-the-air updates and need no release here.

</details>

<p align="center"><sub>© General Alliance Insurance Limited. All rights reserved. The app and its files are provided for use by General Alliance staff only.</sub></p>
