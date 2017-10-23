To migrate your accounts from other 2FA apps you have different options, here I will list the ones known to me.

# General purpose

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

## [freeotp-export](https://github.com/viljoviitanen/freeotp-export)
* **Language**: JavaScript
* **Created by**: [viljoviitanen](https://github.com/viljoviitanen)
* **Requires**: a rooted phone or access to a PC with ADB
* **Generates**: QR codes to be scanned by andOTP