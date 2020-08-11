Most accounts provide you with a nice QR code to scan when enabling two-factor authentication.
But some want you to use a specific app (e.g. their own) even when they are only using a normal OTP algorithm.
On this page I try to collect ways to get the shared secret for such accounts so you can use them with andOTP (or whatever App you want).

**If you know of a way to get to the shared secrets of any accounts like this feel free to add them.**

## Battle.net

* **Tested on**: Linux (Arch Linux)
* **Requirements**:
  * Python 3 
  * [python-bna](https://github.com/jleclanche/python-bna)
  * [qrencode](https://fukuchi.org/works/qrencode/)
* **Description**:
  1. Go to the [Security Settings](https://us.battle.net/account/management/authenticator.html) of your Battle.net account
  2. Click on [Set up your authenticator](https://us.battle.net/account/management/authenticator.html?authenticatorType=MA&ret=)
  3. Verify your account (e.g. by mail)
  4. Skip the download of the authenticator App by clicking on **Continue**
  5. Run `bna new` to create a new authenticator and enter the serial it prints on the website
  6. Run `bna` without arguments to generate a code and enter that as well
  7. Check the box to verify that you want to enter a token every time you login
  8. You should get a message confirming the authenticator was added after finishing
  9. Run `bna show-url` to get your account in UriKey format
  10. Run `bna show-url | qrencode -t UTF8` to encode the UriKey as QR code
  11. Scan the QR code with andOTP (or any other 2FA App)

## Symantec VIP

_NOTE: Paypal supports alternative MFA as of March 2019.[[source]](https://benbrian.net/authenticator-app-support-in-paypal-finally/)_

* **Tested on**: Linux (Arch Linux)
* **Requirements**:
  * Python
  * [python-vipaccess](https://github.com/dlenski/python-vipaccess)
  * [qrencode](https://fukuchi.org/works/qrencode/)
* **Disclaimer**: This description was created for PayPal, it might slightly differ for other pages
* **Short description**:
  1. Log in to PayPal normally and then visit [this link](https://www.paypal.com/cgi-bin/webscr?cmd=_setup-security-key)
  2. Select the second option "Activate your security key"
  3. Run `vipaccess provision -p -t VSMT` in a terminal which will give you an `otpauth://...` URL and an ID that looks something like this: `VSMT12345678`
  4. Copy the URL and run `qrencode -t UTF8 "otpauth://..."` to generate a QR code
  5. Scan the QR code with andOTP (or any other 2FA App)
  6. Copy the ID and paste it into the first field on the website
  7. Wait for your 2FA App to generate two **consecutive** tokens and enter both in the remaining two fields
  8. Hit **Activate** and you're done
* **Full description / Source**: https://medium.com/@dubistkomisch/set-up-2fa-two-factor-authentication-for-paypal-with-google-authenticator-or-other-totp-client-60fee63bfa4f

## twitch.tv

* **Tested on**: Windows 10 (1803) / Chrome Version 66.0.3359.139 (Official Build) (64-bit)
* **Requirements**:
  * Chrome
  * [AuthyToOtherAuthenticator.md](https://gist.github.com/gboudreau/94bb0c11a6209c82418d01a59d958c93)
* **Disclaimer**: This is just one way of extracting codes from Authy, more information can be found on the migration page
* **Short description**:
  1. Log in to twitch.tv normally and then activate 2FA in account settings (this will forcefully sign you up with Authy)
  2. Configure and test 2FA with Authy
  3. Install Authy Chrome plugin found [here](https://chrome.google.com/webstore/detail/authy/gaedmjdfmmahhbjefcbgaolhhanlaolb?hl=en)
  4. Enable Developer mode in extensions chrome://extensions
  5. Find Authy in your extensions and click main.html
  6. You should be presented with Chrome's developer tools with the Console tab open. If not change to the Console tab
  7. Paste the AuthyToOtherAuthenticator code into the console. This should output your shared secret
* **Full description / Source**: https://gist.github.com/gboudreau/94bb0c11a6209c82418d01a59d958c93

## Steam

* **Release Info**: Special feature since **v0.2.8**. Standard feature since **v0.7.1**.
* **Background**: Steam uses a slightly modified version of the standard TOTP algorithm for its Steam Guard. This version uses letters in addition to numbers to encode the OTP token. Since only the encoding is different this was very easy to implement in addition to the standard TOTP tokens. The only challenging part is for the user to get the shared secret (see below).
* **Disclaimer**: Trading won't work if you just use andOTP and not the official authenticator since you won't be able to confirm trades. This will never be implemented as it is far beyond the scope of a simple 2FA app, so please don't ask for it.
* **Description**:
  1. Follow the method for your device in the _SteamTimeIdler_ wiki available [here](https://github.com/SteamTimeIdler/stidler/wiki/Getting-your-%27shared_secret%27-code-for-use-with-Auto-Restarter-on-Mobile-Authentication).
  2. Where it says to get the `"shared_secret"` field, instead get the secret from the `"uri"` field.
     The `"uri"` field follows the more common `otpauth` format which looks like this:

     ```
     "uri":"otpauth:\/\/totp\/Steam:USERNAME?secret=################################&issuer=Steam"
     ```

     You need to grab everything from the end of `?secret=` up to `&issuer=Steam"`.
  3. The resulting string can be input into andOTP as your accounts _Secret_. **Don't forget to check if andOTP displays the same token as the app you used to extract the shared secret!**
