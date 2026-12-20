# Privacy Policy for OTPXor-CLI

**Effective Date:** December 20, 2026  
**Developer:** James Hilton 
**Contact:** https://github.com/jrhilton/OTPXor

## 1. Overview
OTPXor-CLI is a local command-line file encryption utility. Your privacy is important to us. **OTPXor does not collect, store, transmit, or share any personal information, telemetry, usage analytics, or file contents with the developer or any third parties.**

## 2. Data Access and Local File Processing
To perform its core functionality, OTPXor-CLI accesses files and folders on your device solely at your explicit direction when you run commands:
* **Input & Output Files:** Files selected for encryption, decryption, or one-time pad generation are read and written locally on your device. Neither your files nor your cryptographic keys/pads leave your device through the application.
* **Local Configuration:** OTPXor-CLI stores minimal local configuration state (such as Terms & Conditions acceptance status) in a local `settings.ini` file on your machine.
* **Payload Metadata:** When encoding a file, optional metadata fields that you explicitly supply (such as sender name, company name, and original filename) are embedded locally inside the encrypted output payload you create and are never transmitted to us.

## 3. Data Sharing and Third Parties
Because OTPXor-CLI operates entirely offline and collects no data:
* We do not sell, rent, or trade user data.
* We do not use third-party analytics, crash-reporting SDKs, or advertising networks.
* No data is disclosed to third parties.

## 4. User Control and Data Deletion
You remain in full control of all files processed or created by OTPXor-CLI. You can delete any generated payloads, pad files, output files, or the local `settings.ini` file at any time using standard Windows file management tools, or remove the application completely via Windows **Settings > Apps**.

## 5. Children's Privacy
OTPXor-CLI does not knowingly collect any personal information from anyone, including children under the age of 13.

## 6. Changes to This Privacy Policy
If future versions of OTPXor-CLI introduce features that change how data is handled, this Privacy Policy will be updated at this URL with a revised effective date prior to release.

## 7. Contact
If you have questions about this Privacy Policy, please open an issue at https://github.com/jrhilton/OTPXor-CLI
