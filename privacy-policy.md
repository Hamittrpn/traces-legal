# Privacy Policy

**App Name:** Traces  
**Effective Date:** May 3, 2026  
**Last Updated:** June 13, 2026  
**Contact:** tracesapp.support@gmail.com

---

## 1. Introduction

Traces ("we", "our", or "us") is a private communication app designed for couples and close friends. It allows users to leave encrypted messages — called "Traces" — that can only be unlocked when specific real-world conditions are met: arriving at a physical location, scanning a specific object via augmented reality, or reaching a set time.

We built Traces with a privacy-first architecture. We do not operate our own backend servers. Your Traces and pairing data live on your device and in your personal iCloud account. The only data that leaves this private environment is a limited amount of diagnostic and usage information processed by Google Firebase to keep the app stable and improve it (described in Section 2.6). We never transmit the content of your Traces to Firebase or to us.

This Privacy Policy explains what data we collect, how we use it, and what rights you have.

---

## 2. Data We Collect and Why

### 2.1 Location Data

**What:** Precise GPS coordinates you choose when creating a location-locked Trace.

**Why:** To define the geographic area (geofence) that unlocks a Trace. CoreLocation monitors whether the recipient has entered the defined region.

**How it's stored:** Locally on-device via SwiftData and synced to your private iCloud account via CloudKit. Your precise location is never sent to us or to any third-party analytics provider.

**Permission required:** "Allow While Using App" or "Always Allow" (for background geofence monitoring). You can revoke this at any time in iOS Settings → Privacy & Security → Location Services → Traces.

---

### 2.2 Camera and Augmented Reality

**What:** Camera frames processed in real time to detect reference images for AR-locked Traces.

**Why:** ARKit uses your camera to recognize physical objects or images that trigger an AR-locked Trace.

**How it's stored:** Camera frames are processed entirely on-device and are never saved, uploaded, or transmitted anywhere. Reference images you anchor a Trace to are stored locally and in your private iCloud.

**Permission required:** Camera access. You can revoke this in iOS Settings → Privacy & Security → Camera → Traces.

---

### 2.3 Face ID / Touch ID (Biometric Authentication)

**What:** Biometric authentication via Apple's LocalAuthentication framework.

**Why:** To protect access to locked and unlocked Traces.

**How it's stored:** We never see, store, or process biometric data. Authentication is handled entirely by iOS. We only receive a boolean success/failure result.

---

### 2.4 iCloud / CloudKit

**What:** Trace content (message text, media, lock type, coordinates, unlock date, reference image identifiers), your chosen display name and avatar, and partner pairing data.

**Why:** To sync Traces between your devices and to securely share a Trace with your paired partner — without a third-party messaging server.

**How it's stored:** Data is stored in your personal iCloud account under your Apple ID using Apple's CloudKit databases. Message text and other sensitive fields are protected with CloudKit field-level encryption; media and avatars are stored with Apple's at-rest encryption inside an access-controlled shared zone that only you and your paired partner can access. Your display name is published to a shared directory so partners can identify you. We do not have access to the content of your private Traces.

**Requirement:** An active iCloud account is required to send or receive Traces with a partner.

---

### 2.5 Notifications

**What:** Local and push notifications triggered when a geofence is entered or a time-locked Trace becomes available, and silent notifications used to sync new Traces.

**Why:** To alert the recipient that a Trace has been unlocked and to keep paired devices in sync.

**How it's stored:** Notification payloads are handled by iOS and Apple Push Notification service (APNs). We do not store notification history on any server.

**Permission required:** Notification access. You can manage this in iOS Settings → Notifications → Traces.

---

### 2.6 Analytics and Diagnostics (Google Firebase)

To keep the app stable and understand how features are used, Traces uses **Google Firebase** — specifically **Firebase Crashlytics** (crash and stability reporting) and **Firebase Analytics** (aggregate usage analytics). These run in the released app and are not strictly opt-in, but the data they collect is limited and pseudonymous.

**What Firebase may collect:**

- **Crash and diagnostic data** — crash logs, performance and stability information used to diagnose bugs.
- **Usage data** — anonymous, aggregate interaction events (for example, which lock type was selected or whether a Trace contained media). These events contain **metadata only** — never the text, photos, videos, audio, recipient identity, or any content of your Traces.
- **Identifiers** — a pseudonymous user identifier derived from your iCloud (CloudKit) record name, and a device identifier (Apple's Identifier for Vendor, IDFV).
- **Approximate (coarse) location** — Firebase may infer your approximate location from your IP address for analytics. We do not send your precise GPS location to Firebase.

**How we use it:** Solely to fix crashes, measure feature usage, and improve the app. This data is **not linked to your real-world identity**, is **never used for advertising**, and is **never used to track you across other apps or websites**. We do not sell or share it with data brokers.

Apple processes the App Store purchase if you buy the optional premium upgrade (see Section 2.7); we never receive your payment card details.

You can find Google's privacy practices at [policies.google.com/privacy](https://policies.google.com/privacy) and Firebase's data handling at [firebase.google.com/support/privacy](https://firebase.google.com/support/privacy).

---

### 2.7 In-App Purchases

Traces offers an optional premium upgrade. Purchases are processed entirely by **Apple's App Store / StoreKit**. We do not receive or store your payment card or billing details — Apple handles all payment processing and shares only the purchase/entitlement status needed to unlock premium features on your device.

---

## 3. Data We Do NOT Collect

We want to be explicit about what we never do:

- We do not collect your name, email address, or phone number on our own servers (we have none).
- We do not use advertising SDKs, ad networks, or cross-app/cross-site tracking.
- We do not sell, rent, or share your personal data with data brokers or advertisers.
- We do not have access to the content of your private Traces.
- We never send your Trace content, photos, videos, audio, precise location, or partner identity to Firebase — only the limited diagnostic and usage metadata described in Section 2.6.

---

## 4. Data Sharing

Your data is shared only in the following narrow circumstances:

| Recipient | What | Why |
|-----------|------|-----|
| Your paired partner | Trace content and lock metadata | Core app functionality — you explicitly send a Trace to them |
| Apple (iCloud / CloudKit) | Your Traces and pairing data | Sync and delivery infrastructure (your own iCloud account) |
| Apple (APNs) | Notification triggers | Delivering unlock and sync notifications |
| Apple (App Store / StoreKit) | Purchase / entitlement status | Processing the optional premium upgrade |
| Google (Firebase) | Crash, diagnostic, usage metadata, and pseudonymous identifiers | App stability and analytics (Section 2.6) |

No other sharing occurs. We never share the content of your Traces with Google or any analytics provider.

---

## 5. Data Retention and Deletion

**On your device:** Traces are stored locally via SwiftData. Deleting the app removes all local data immediately.

**In iCloud:** Your CloudKit data persists in your iCloud account. You can delete it by:
- Deleting individual Traces within the app.
- Going to iOS Settings → [Your Name] → iCloud → Manage Account Storage → Traces → Delete Data.

**Shared Traces:** When you delete a Trace you have shared with your partner, it is removed from the shared CloudKit database. Your partner's local copy may remain on their device until they also delete it.

**Analytics and crash data:** Diagnostic and usage data processed by Firebase is retained according to Google's retention policies. You can reset your advertising/analytics identifiers in iOS Settings at any time.

We do not retain copies of your Trace content after you delete the app and clear your iCloud data, because we hold no copies.

---

## 6. Children's Privacy

Traces is not directed at children under the age of 13 (or 16 in the European Economic Area). We do not knowingly collect personal data from children. If you believe a child has used the app, please contact us at tracesapp.support@gmail.com and we will take appropriate steps.

---

## 7. International Users (GDPR / EU)

If you are located in the European Economic Area (EEA), the United Kingdom, or Switzerland, the following applies:

**Legal basis for processing:**
- Legitimate interest: app functionality (geofencing, AR detection, notifications) and limited analytics/crash diagnostics to keep the app secure and stable.
- Contract performance: delivering Traces to your partner and providing purchased premium features.
- Consent: biometric authentication, location "Always Allow."

**Your rights under GDPR:**
- **Access:** You can view all your Trace data within the app.
- **Portability:** Your data is in your iCloud account, accessible via Apple's data export tools.
- **Erasure:** Delete Traces in-app and clear CloudKit data as described in Section 5.
- **Restriction / Objection:** Revoke permissions at any time in iOS Settings.
- **Complaint:** You have the right to lodge a complaint with your local data protection authority.

For your Trace content, because we do not operate servers and do not hold copies, most requests can be fulfilled directly through iOS and iCloud settings. For diagnostic/analytics data processed by Firebase, you may contact us at tracesapp.support@gmail.com.

---

## 8. Security

- Sensitive Trace fields (message text, unlock conditions, reactions) are protected with CloudKit field-level encryption; all CloudKit data is encrypted in transit (TLS) and at rest by Apple.
- Media and reference images are stored in an access-controlled shared zone in your private CloudKit container, accessible only to you and your paired partner.
- Biometric authentication (Face ID / Touch ID) gates access to Traces on-device.
- Aside from Google Firebase (analytics and crash reporting, described in Section 2.6), no third-party SDKs with network access are included in the app.

We follow Apple's security best practices and rely on Apple's infrastructure for data protection. That said, no system is perfectly secure. Use a strong iCloud password and enable two-factor authentication on your Apple ID.

---

## 9. Third-Party Services

Traces relies primarily on Apple's first-party frameworks, plus Google Firebase for stability and analytics:

| Service | Purpose | Privacy Policy |
|---------|---------|----------------|
| Apple CloudKit | Data sync and partner sharing | [apple.com/legal/privacy](https://www.apple.com/legal/privacy/) |
| Apple Push Notification service (APNs) | Unlock and sync notifications | [apple.com/legal/privacy](https://www.apple.com/legal/privacy/) |
| Apple App Store / StoreKit | In-app purchases | [apple.com/legal/privacy](https://www.apple.com/legal/privacy/) |
| Apple ARKit | AR image recognition | Processed on-device, no data leaves the device |
| Apple CoreLocation | Geofencing | Processed on-device |
| Apple LocalAuthentication | Biometric unlock | Processed on-device by iOS |
| Google Firebase (Analytics & Crashlytics) | Usage analytics and crash reporting | [firebase.google.com/support/privacy](https://firebase.google.com/support/privacy) · [policies.google.com/privacy](https://policies.google.com/privacy) |

We do not integrate any third-party advertising networks or social login services.

---

## 10. Changes to This Policy

We may update this policy when new features are added or legal requirements change. When we do:

- The "Last Updated" date at the top of this page will be updated.
- For significant changes, we will notify you via an in-app message.

Continued use of the app after changes constitutes acceptance of the updated policy.

---

## 11. Contact

If you have any questions, concerns, or requests regarding this Privacy Policy:

**Email:** tracesapp.support@gmail.com  
**App:** Traces  

We aim to respond within 5 business days.

---

*This privacy policy reflects the actual technical architecture of Traces: no backend messaging servers, all Trace content on-device and in your personal iCloud account, with only limited, pseudonymous diagnostic and usage data processed by Google Firebase to keep the app stable and improve it.*
