## Table of contents
* [(1) How can I unlock the app with my fingerprint?](#user-content-faq1)
* [(2) Why is "Automatically backup on new entries" grayed out in the settings?](#user-content-faq2)
* [(3) The generated tokens are not working!](#user-content-faq3)
* [(4) I reinstalled the app, but it still has my old data and password!](#user-content-faq4)

## FAQ

<a name="faq1"></a>
**(1) How can I unlock the app with my fingerprint?**

There is currently only one option to unlock andOTP with a fingerprint. For that the following two settings have to be set:

 * **Database encryption** has to be set to **Android KeyStore**
 * **Authentication** has to be set to **Device credentials**

In the future it is planed to add an optional fingerprint login to the **Password / PIN** encryption, but this will require a major rework of the code so it will have to wait a while until I find the time to properly implement it.

<a name="faq2"></a>
**(2) Why is "Automatically backup on new entries" grayed out?**

To be able to use this function several conditions have to be met:

1. **Storage permissions** have to be granted for andOTP
2. The following settings have to be set:
    * **Append date to filename** has to be **enabled**
    * **Ask for filename** has to be **disabled**
    * **Backup directory** has to be set and point to an existing folder
    * **Backup password** has to be set


<a name="faq3"></a>
**(3) The generated tokens are not working!**

Tokens using the [TOTP algorithm](https://en.wikipedia.org/wiki/Time-based_One-time_Password_algorithm) (the ones that get re-generated every 30 s) are calculated based on the current time, which has to match between the phone and the server you are trying to authenticate to. Since they are usually only valid for 30 s, even small deviations of just 1 min can cause them to fail. In most cases the easiest way to ensure your phone is using the correct time is to use the automatic time settings of Android.

Which timezone you are on should not matter for the generation of the tokens since the time is converted to [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) before the calculation. But you have to make sure that the current local time and the timezone set in your phone match each other, otherwise a wrong UTC value is calculated. In most cases the automatic settings in Android should take care of this.

Related issues: [[Information] UTC -3 Sao Paulo without Summer Time (#404)](https://github.com/andOTP/andOTP/issues/404)

<a name="faq4"></a>
**(4) I reinstalled the app, but it still has my old data and password!**

This is most likely because your phone is configured to use Google Backup, which restores your old settings when you reinstall the app.
If you want to get rid of your old data you can do the following:

1. Go to your phones settings
2. Go to **Apps -> andOTP -> Storage & cache**
3. Select **Clear storage** and confirm

After that the apps old data should have been wiped and you can set it up from scratch again.

The exact options for step 2 might be named slightly different between different Android versions and device vendors and you might have to click something like **Show all apps** before you see **andOTP** listed.