As some of you might already have seen I am currently in the process of rewriting andOTP from scratch. I wanted to leave some explanation as to why I chose to do this and inform you on the current progress.

# Reason for The Rewrite

The most important reason for me deciding to rewrite the entire app from scratch is the encryption backend. As some of you might know this app started as a fork of an [already existing OTP app](https://github.com/0xbb/otp-authenticator) that I really liked but was not updated since 2015 and was missing some features I liked to see. So when I started working on it to implement some of those features I didn't plan on the large success of andOTP and was only working on it for myself. At that point I didn't have any knowledge or experience in Android development so I left most of the original app intact just adding new features on top.

After I spent a lot of time working on andOTP, collecting more and more experience, and the issues and feature request started coming in, I realized that some of the original design decisions would need to be changed in order to make some of it work. For a while I tried to work around it and implement as much as I could but after a while I was hitting more and more walls. At this point sadly changes of the underlying structures of the app won't be possible without breaking lots of stuff, so instead I opted to stop adding new features and focus on rewriting the app from scratch the way I want.

# Current status of The Rewrite

I already started working on the rewrite in a private repo and it will made public as soon as I get something even remotely functional. Sadly due to personal reasons I currently don't have a lot of time to spend working on this or andOTP, so it will be a while until I get something decent. Below you find a checklist with the parts I am currently working on:

* [ ] **Encryption backend**
  - [x] **Password-based encryption**
  - [ ] **Fingerprint login**
* [x] **OTP algorithms**
  - [x] **TOTP**
  - [x] **HOTP**
  - [ ] Steam
* [ ] **Basic UI**
* [ ] **Basic OTP functions**
* [ ] **Backup and restore**
  - [ ] **Plain-text**
  - [ ] OpenPGP
  - [ ] Custom encryption

The **bold** ones are the most important goals, once those are reached an alpha version as well as the source code will be released.

# Plans

* **Technologies**: Kotlin + AndroidX
* **Min. SDK**: 21 (Android 5.1)
* **Encryption**: AES/GCM/NoPadding (128bit or 256bit if it still feels fluid)
* **Key derivation**: currently PBKDF2 with optional KeyStore-based fingerprint unlock (maybe I will switch to Argon2 at some point if I can find a decent Android implementation)