---
layout: default
title: Privacy Policy — Beaver State Fling
---

# Privacy Policy

**Beaver State Fling App**
**Effective Date:** March 15, 2026
**Last Updated:** March 15, 2026

## Introduction

The Beaver State Fling app ("the App") is developed and maintained by Seth Alan Software in partnership with Stumptown Disc Golf. The App is a tournament companion for the Beaver State Fling disc golf tournament held at Milo McIver State Park, Estacada, Oregon.

This Privacy Policy explains what information we collect, how we use it, and your rights regarding your data.

## Information We Collect

### Push Notification Tokens

When you grant notification permission, the App registers a Firebase Cloud Messaging (FCM) token with our servers. This token is a device identifier used solely to deliver tournament announcements to your device. It does not identify you personally.

### Admin Authentication

Tournament administrators sign in with an email address and password to manage tournament content. These credentials are stored and managed by Supabase Auth (our backend provider). Regular app users do not create accounts or provide any personal information.

### Locally Cached Content

The App caches tournament content (caddie book, venue info, announcements) locally on your device using an SQLite database. This data is stored only on your device and is used to provide offline access at the tournament venue.

### Information We Do Not Collect

- We do not collect analytics or usage data
- We do not track your location
- We do not use advertising identifiers
- We do not collect personal information from regular (non-admin) users
- We do not use cookies or similar tracking technologies

## How We Use Your Information

| Information | Purpose |
|-------------|---------|
| FCM push notification token | Delivering tournament announcements to your device |
| Admin email and password | Authenticating tournament administrators for content management |
| Cached tournament content | Providing offline access to caddie book, venue info, and announcements |

## Third-Party Services

The App uses the following third-party services:

- **Firebase Cloud Messaging (Google)** — Push notification delivery. [Google Privacy Policy](https://policies.google.com/privacy)
- **Supabase** — Backend database, authentication, and file storage. [Supabase Privacy Policy](https://supabase.com/privacy)

These services may collect limited technical data (such as IP addresses) as part of their normal operations. Please refer to their respective privacy policies for details.

## Data Retention

- **FCM tokens** are stored on our servers until the App is uninstalled or the token expires. Expired or invalid tokens are automatically removed.
- **Admin credentials** are stored by Supabase Auth for as long as the admin account exists.
- **Locally cached content** remains on your device until you clear it from the App's Settings screen or uninstall the App.

## Data Deletion

- **Regular users:** Clear all locally stored data from the App's Settings screen (Settings → Clear Cache). Uninstalling the App removes all local data. FCM tokens are automatically invalidated upon uninstall.
- **Admin users:** Contact us at the email below to request deletion of your admin account and associated data.

## Data Security

We use industry-standard security measures to protect your data:

- All network communication uses HTTPS/TLS encryption
- Database access is protected by Row-Level Security (RLS) policies
- Admin authentication uses secure password hashing
- No sensitive data is stored in application code

## Children's Privacy

The App is not directed at children under the age of 13. We do not knowingly collect personal information from children under 13. If you believe we have inadvertently collected information from a child under 13, please contact us and we will promptly delete it.

## Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be communicated via an announcement in the App. The "Last Updated" date at the top of this page will be revised accordingly.

## Contact Us

If you have questions about this Privacy Policy or your data, please contact us:

**Email:** privacy@sethalan.com
**Developer:** Seth Alan Software
**Tournament Organizer:** Stumptown Disc Golf

---

*This privacy policy applies to the Beaver State Fling app available on the Apple App Store, Google Play Store, and at app.beaverstatefling.com.*
