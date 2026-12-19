# Privacy Policy for Aéris Carnet

**Last updated:** December 19, 2026

Aéris Carnet ("we", "our", or "the app") is committed to protecting your privacy. This Privacy Policy outlines how your information is handled when using our Android application.

> **Current version (1.2.0 and later free builds):** in-app purchases and the real-time flight lookup / sync features are not available. The sections below that describe them apply only if those features are offered in a future version, and this policy will be updated before that happens.

## 1. Offline-First Architecture & Data Ownership
Aéris Carnet is engineered as an **offline-first, client-side personal flight logbook**.
- All your personal flight records, ticket information, notes, and passport stamps are stored **locally on your device** in a private SQLite/Room database.
- We do not operate user accounts or a database of your flight history, and we do not sell or monetize it. The only server we operate is a small proxy for the real-time flight lookup feature (not available in the current version). When you voluntarily use the real-time flight lookup feature, only the queried flight designator and date are sent to the aviation schedule API. The lookup does not transmit your stored logbook history. Section 4 describes how backups can transfer your records to your Google account.

## 2. Permissions Used by the App
- **CAMERA (`android.permission.CAMERA`)**: Used exclusively on-device when you choose to scan a boarding pass via Google ML Kit Barcode Scanning. The photo you take is processed on your device. A copy is kept only if you attach it to a flight as a ticket photo. Scanning does not send the image to a server. Attached photos are included if you choose to back up to Google Drive (see section 4).
- **INTERNET (`android.permission.INTERNET`)**: Used for:
  1. Downloading airline brand logos and aircraft manufacturer emblems for offline caching.
  2. The Google SDK traffic described in section 5: Play Integrity preparation when the app starts, ML Kit technical telemetry, and scanner resources that Google Play services may download.
  3. Retrieving live flight schedule details (via public aviation APIs) when you search a flight designator (not available in the current version).
  4. Google Play Billing purchase verification and status reconciliation (not used in the current version).
  5. Transferring your flight records and attached ticket photos to or from your Google Drive when you choose to back up or restore them (see section 4).
- **BILLING (`com.android.vending.BILLING`)**: Not requested by the current free version. Versions that offer purchases declare it for Google Play's official billing system.

## 3. In-App Purchases & Subscriptions
All transactions are handled directly and securely by Google Play. We do not collect, process, or store your credit card numbers, billing addresses, or payment credentials. Your entitlement status is verified on-device via Google Play Billing Client and secured in encrypted local storage (`EncryptedSharedPreferences`).

## 4. Backups and Data Transfer
If you have Android Auto-Backup or Google One cloud backup enabled on your device:
- Your local flight logs may be backed up to your personal private Google Drive account under Android's standard app data backup policy.
- Pro entitlement credentials and device Keystore keys are strictly excluded from backups (`data_extraction_rules.xml`) to safeguard security and license integrity.

**Google Drive backup (optional, started by you).** In Settings you can back up to, or restore from, Google Drive. The app transfers the backup file only when you choose to back up or restore and have granted the app access to your Google Drive app data.
- The backup contains your flight records and the boarding pass photos you attached. It does not contain purchase or entitlement data.
- It is stored in your own Google Drive, in a hidden app-data area that only this app can read. The app requests only the `drive.appdata` permission, so it cannot see or change any other file in your Drive.
- The file goes directly from your device to Google. We do not receive it and have no access to it or to your Google account.
- To delete the backup, open Google Drive on the web, then Settings > Manage apps > Aéris Carnet > Delete hidden app data. You can remove the app's access at https://myaccount.google.com/permissions.

## 5. Third-Party Services & Network Requests
The app contacts the following external services. Some requests happen automatically (Play Integrity preparation at startup, ML Kit telemetry, logo downloads when a screen shows an airline); others only when you use a feature:
- **Google Play Services**: For In-App Billing processing, ML Kit Document Scanning, and Barcode Parsing.
- **Google Drive (optional backup)**: Only when you use the backup or restore buttons in Settings, the app signs in through Google Play services and transfers your backup file to or from your own Google Drive, as described in section 4.
- **AviationStack (Optional Search)**: When you manually search a flight number/date, the query parameters are sent to AviationStack's public aviation API to fetch schedule details.
- **Google ML Kit (barcode and document scanning)**: Scanning runs on your device. ML Kit does not send the images to Google for scanning. Like all ML Kit apps, the SDK sends Google technical telemetry (per-installation identifier, device and app information, API configuration, latency and error codes) over HTTPS. See https://developers.google.com/ml-kit/android-data-disclosure.
- **Google Play Integrity**: When the app starts, it prepares Google Play Integrity, which lets Google verify that the app and device are genuine (app metadata, license status, device attestation). Google states this data is not transferred to third parties. See https://developer.android.com/google/play/integrity/terms.
- **Public Airline & Aircraft Image CDNs**: Public airline logos and aircraft manufacturer emblems are retrieved on-demand from public content delivery networks (`pics.avs.io`, `images.kiwi.com`, and `upload.wikimedia.org`) for local caching. These requests only transmit standard HTTP headers and your IP address to retrieve image assets.

## 6. Children's Privacy
Aéris Carnet does not knowingly collect or solicit personal information from children under the age of 13.

## 7. Data Retention and Deletion
Aéris Carnet puts you in complete control of your data:
- **Instant In-App Deletion**: You can permanently delete any individual flight record, scanned barcode, or ticket photo at any time directly within the app (tap on any flight card or ticket detail and select Delete).
- **Complete Local Purge**: Clearing the application data/storage via your Android system settings (`Settings -> Apps -> Aéris Carnet -> Storage -> Clear Data`) or uninstalling the app permanently purges the flight logs, ticket images, and cached assets stored by the app on that device. It does not remove files you exported or shared, existing Android cloud backups (see below), optional Google Drive backups (see section 4), or the technical telemetry already sent by the Google SDKs listed in section 5.
- **Cloud Backup Deletion**: If you have enabled Android Auto-Backup or Google One cloud backup, you can delete your stored app backup at any time through your Google Drive app backup management settings.

## 8. Changes to This Privacy Policy
We may update our Privacy Policy from time to time. Any changes will be posted within this document at https://github.com/kijonggong/aeris-carnet-legal.

## 9. Contact Us
If you have questions, feedback, or concerns regarding our Privacy Policy or data handling practices, please contact us at:
- **Developer Email**: `kijong1002@gmail.com`
- **GitHub Issues**: https://github.com/kijonggong/aeris-carnet-legal/issues
