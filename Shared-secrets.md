Most accounts provide you with a nice QR code to scan when enabling two-factor authentication.
But some want you to use a specific app (e.g. their own) even when they are only using a normal OTP algorithm.
On this page I try to collect ways to get the shared secret for such accounts so you can use them with andOTP (or whatever App you want).

**If you know of a way to get to the shared secrets of any accounts like this feel free to add them.**

# Battle.net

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
  5. Run `bna --new` to create a new authenticator and enter the serial it prints on the website
  6. Run `bna` without arguments to generate a code and enter that as well
  7. Check the box to verify that you want to enter a token every time you login
  8. You should get a message confirming the authenticator was added after finishing
  9. Run `bna --otpauth-url` to get your account in UriKey format
  10. Run `bna --otpauth-url | qrencode -t UTF8` to encode the UriKey as QR code
  11. Scan the QR code with andOTP (or any other 2FA App)