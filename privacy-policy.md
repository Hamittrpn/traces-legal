# Privacy Policy

**App Name:** Traces  
**Effective Date:** May 3, 2026  
**Last Updated:** May 3, 2026  
**Contact:** hamittirpan@gmail.com

---

## 1. Introduction

Traces ("we", "our", or "us") is a private communication app designed for couples and close friends. It allows users to leave encrypted messages — called "Traces" — that can only be unlocked when specific real-world conditions are met: arriving at a physical location, scanning a specific object via augmented reality, or reaching a set time.

We built Traces with a privacy-first architecture. We do not operate any external servers. Your data lives on your device and in your personal iCloud account.

This Privacy Policy explains what data we collect, how we use it, and what rights you have.

---

## 2. Data We Collect and Why

### 2.1 Location Data

**What:** Precise GPS coordinates you choose when creating a location-locked Trace.

**Why:** To define the geographic area (geofence) that unlocks a Trace. CoreLocation monitors whether the recipient has entered the defined region.

**How it's stored:** Locally on-device via SwiftData and synced to your private iCloud account via CloudKit. Location data is never sent to our servers — because we have none.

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

**What:** Trace content (message text, lock type, coordinates, unlock date, reference image identifiers) and partner pairing data.

**Why:** To sync Traces between your devices and to securely share a Trace with your paired partner — without a third-party server.

**How it's stored:** Data is stored in your personal iCloud account under your Apple ID. We use Apple's CloudKit private and shared databases. We do not have access to your iCloud data.

**Requirement:** An active iCloud account is required to send or receive Traces with a partner.

---

### 2.5 Notifications

**What:** Local and push notifications triggered when a geofence is entered or a time-locked Trace becomes available.

**Why:** To alert the recipient that a Trace has been unlocked.

**How it's stored:** Notification payloads are handled by iOS and Apple Push Notification service (APNs). We do not store notification history on any server.

**Permission required:** Notification access. You can manage this in iOS Settings → Notifications → Traces.

---

### 2.6 App Usage Data (Diagnostics)

**What:** Crash reports and basic diagnostic data.

**Why:** To identify and fix bugs.

**How it's stored:** If you have opted in to sharing diagnostics with app developers via iOS Settings → Privacy & Security → Analytics & Improvements, Apple may share anonymized crash logs with us. We do not use any third-party analytics SDK (e.g., Firebase, Mixpanel, Amplitude).

---

## 3. Data We Do NOT Collect

We want to be explicit about what we never do:

- We do not collect your name, email address, or phone number.
- We do not build user profiles or behavioral models.
- We do not use advertising SDKs or tracking frameworks.
- We do not sell, rent, or share your data with any third party.
- We do not have access to the content of your Traces.
- We do not store any data on our own servers — we have none.

---

## 4. Data Sharing

Your data is shared only in the following narrow circumstances:

| Recipient | What | Why |
|-----------|------|-----|
| Your paired partner | Trace content and lock metadata | Core app functionality — you explicitly send a Trace to them |
| Apple (iCloud/CloudKit) | Encrypted Trace data | Sync and delivery infrastructure |
| Apple (APNs) | Notification triggers | Delivering unlock notifications |
| Apple (optional) | Anonymized crash logs | Bug diagnostics, only if you opted in to iOS diagnostics sharing |

No other sharing occurs.

---

## 5. Data Retention and Deletion

**On your device:** Traces are stored locally via SwiftData. Deleting the app removes all local data immediately.

**In iCloud:** Your CloudKit data persists in your iCloud account. You can delete it by:
- Deleting individual Traces within the app.
- Going to iOS Settings → [Your Name] → iCloud → Manage Account Storage → Traces → Delete Data.

**Shared Traces:** When you delete a Trace you have shared with your partner, it is removed from the shared CloudKit database. Your partner's local copy may remain on their device until they also delete it.

We do not retain any data after you delete the app and clear your iCloud data, because we hold no copies.

---

## 6. Children's Privacy

Traces is not directed at children under the age of 13 (or 16 in the European Economic Area). We do not knowingly collect personal data from children. If you believe a child has used the app, please contact us at hamittirpan@gmail.com and we will take appropriate steps.

---

## 7. International Users (GDPR / EU)

If you are located in the European Economic Area (EEA), the United Kingdom, or Switzerland, the following applies:

**Legal basis for processing:**
- Legitimate interest: app functionality (geofencing, AR detection, notifications)
- Contract performance: delivering Traces to your partner
- Consent: biometric authentication, location "Always Allow"

**Your rights under GDPR:**
- **Access:** You can view all your data within the app.
- **Portability:** Your data is in your iCloud account, accessible via Apple's data export tools.
- **Erasure:** Delete Traces in-app and clear CloudKit data as described in Section 5.
- **Restriction / Objection:** Revoke permissions at any time in iOS Settings.
- **Complaint:** You have the right to lodge a complaint with your local data protection authority.

Since we do not operate servers and do not hold your data, most requests can be fulfilled directly through iOS and iCloud settings without needing to contact us.

---

## 8. Security

- All data synced via CloudKit is encrypted in transit (TLS) and at rest by Apple.
- Biometric authentication (Face ID / Touch ID) gates access to Traces on-device.
- No third-party SDKs with network access are included in the app.
- Reference images used for AR recognition are stored in your private CloudKit container, inaccessible to us.

We follow Apple's security best practices and rely on Apple's infrastructure for data protection. That said, no system is perfectly secure. Use a strong iCloud password and enable two-factor authentication on your Apple ID.

---

## 9. Third-Party Services

Traces relies exclusively on Apple's first-party frameworks and services:

| Service | Purpose | Privacy Policy |
|---------|---------|----------------|
| Apple CloudKit | Data sync and partner sharing | [apple.com/legal/privacy](https://www.apple.com/legal/privacy/) |
| Apple Push Notification service (APNs) | Unlock notifications | [apple.com/legal/privacy](https://www.apple.com/legal/privacy/) |
| Apple ARKit | AR image recognition | Processed on-device, no data leaves the device |
| Apple CoreLocation | Geofencing | Processed on-device |
| Apple LocalAuthentication | Biometric unlock | Processed on-device by iOS |

We do not integrate any third-party analytics, advertising, crash reporting (beyond optional Apple diagnostics), or social login services.

---

## 10. Changes to This Policy

We may update this policy when new features are added or legal requirements change. When we do:

- The "Last Updated" date at the top of this page will be updated.
- For significant changes, we will notify you via an in-app message.

Continued use of the app after changes constitutes acceptance of the updated policy.

---

## 11. Contact

If you have any questions, concerns, or requests regarding this Privacy Policy:

**Email:** hamittirpan@gmail.com  
**App:** Traces  

We aim to respond within 5 business days.

---

*This privacy policy was written to reflect the actual technical architecture of Traces: no external servers, no third-party SDKs, all data on-device and in your personal iCloud account.*
