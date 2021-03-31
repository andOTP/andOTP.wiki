To migrate your accounts from other 2FA apps you have different options, here I will list the ones known to me.

# General purpose

## [googleOTP-to-andOTP](https://github.com/wmdebrito/googleOTP-to-andOTP)
* **Language**: Python | protoc | protobuf
* **Created by**: [wmdebrito](https://github.com/wmdebrito)
* **Requires**: Scan QRCode, convert, and download to phone
* **Generates**:
  - JSON file to be imported by andOTP as backup 
* **Supports**:
  - Google Authenticator

## [otpauth](https://github.com/dim13/otpauth)
* **Language**: Go | protobuf
* **Created by**: [dim13](https://github.com/dim13)
* **Requires**: Scan QR-Code
* **Generates**:
  - Plain `otpauth://` links
  - `otpauth://` QR-Codes
  - Evaluates codes | serves HTTP page with QR and codes
* **Supports**:
  - Google Authenticator

## [android-otp-extractor](https://github.com/puddly/android-otp-extractor)
* **Language**: Python
* **Created by**: [puddly](https://github.com/puddly)
* **Requires**: a rooted phone and access to a PC with ADB and Python 3.6+
* **Generates**:
  - QR codes to be scanned by andOTP
  - JSON file to be imported by andOTP as backup (with the `--andotp-backup` option)
* **Supports**:
  - Google Authenticator
  - Microsoft Authenticator
  - Authy
  - Duo Mobile
  - FreeOTP

# FreeOTP

## [freeotp_migrate.py](https://www.stavros.io/tips/migrate-freeotp-to-andotp/)
* **Language**: Python
* **Created by**: [skorokithakis](https://github.com/skorokithakis) (see [#66](https://github.com/flocke/andOTP/issues/66))
* **Requires**: access to a PC with ADB and Python 3, rooted phone
* **Generates**: JSON files to be imported as backup in andOTP

## [freeotp-export](https://github.com/viljoviitanen/freeotp-export)
* **Language**: JavaScript
* **Created by**: [viljoviitanen](https://github.com/viljoviitanen)
* **Requires**: a rooted phone **or** access to a PC with ADB
* **Generates**: QR codes to be scanned by andOTP

## [freeotp-to-andotp](https://github.com/rich-murphey/freeotp-to-andotp)
* **Language**: Python
* **Created by**: [rich-murphey](https://github.com/rich-murphey)
* **Requires**: upload freeotp backup to computer, convert, and download to phone
* **Generates**: A andotp json backup file.

# [OneTimePad (discontinued project)](https://github.com/kckrinke/onetimepad)
* In the latest version of OneTimePad you can manually list the account label and the shared secret (one-by-one) when you long-press each of the accounts and then on the "eyes" icon on top. Also the QR code is shown which you can scan by andOTP. This was introduced in commit https://github.com/kckrinke/onetimepad/commit/55aef4e6fc20586e9ec5783e645ba0d843e524ea .
* **Generates**: QR codes (and shared-secret text so that you can write it down) to be scanned by andOTP

# Authenticator Plus

## [Authenticator Plus to andOTP Magiculator](https://github.com/adiov/authplus-to-andotp-magiculator)
* **Language**: Python
* **Created by**: [adiov](https://github.com/adiov) (see [#674](https://github.com/flocke/andOTP/issues/674))
* **Requires**: Authenticator Plus backup database (usually authplus.db)
* **Generates**: Plaintext JSON file to be imported as backup in andOTP