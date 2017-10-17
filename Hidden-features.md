This page describes the hidden (experimental) features implemented in andOTP.
Most of these features will be **non-standard OTP algorithms** that were implemented on special request.
Since I don't have time to fully support every algorithm out there those are hidden and **only for users that know what they are doing**.
There will be **no further support** for those algorithms other than implementing them.
In most cases the user will have to figure out how to get their **shared secret** for the account they want to add by themselves. Remember: **Google is your friend**! Any questions on how to get the secret will be ignored (like I said, no further support).

# How to enable the hidden features

0. This only works with andOTP versions **newer than v0.2.8**
1. Go to the "About" page in andOTP
2. Find the tile that says "Version"
3. Tap it seven times (will start to count after 3 taps)
4. Read **and understand** the dialog that pops up
5. Click on "OK"

After the features are enabled they will persist until you clear the apps data.
Even then already added accounts with non-standard algorithms will still work, you just won't be able to add new ones.

# Hidden features

## SteamGuard codes
* **Supported since**: **v0.2.8**
* **Description**: Steam uses a slightly modified version of the standard TOTP algorithm for its SteamGuard. This version uses letters in addition to numbers to encode the OTP token. Since only the encoding is different this was very easy to implement in addition to the standard TOTP tokens. The only challenging part is for the user to get the shared secret (see below).
* **How to get the shared secret**: