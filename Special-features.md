This page describes the hidden special features implemented in andOTP.
Most of these features will be **non-standard OTP algorithms** that were implemented on special request.
Since I don't have time to fully support every algorithm out there those are hidden and **only for users that know what they are doing**.
There will be **no further support** for those algorithms other than implementing them.
In most cases the user will have to figure out how to get their **shared secret** for the account they want to add by themselves. Remember: **Google is your friend**! Any questions on how to get the secret will be ignored (like I said, no further support).

# How to enable the special features

0. This only works with andOTP versions **newer than v0.2.8**
1. Go to the "About" page in andOTP
2. Find the tile that says "Version"
3. Tap it 7 times (will start to count after 3 taps)
4. Read **and understand** the dialog that pops up
5. Click on "OK"

After the features are enabled they will persist until you clear the apps data.
Even then already added accounts with non-standard algorithms (from a restored backup for example) will still work, you just won't be able to add new ones.

# Special features

## Settings

### Enable screenshots
* **Supported since**: **v0.3.1**
* **Description**: Allows developers (and users) to take screenshots of the main screen without having to re-compile the app.