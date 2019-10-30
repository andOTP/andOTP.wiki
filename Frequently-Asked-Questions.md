## Table of contents
* [(1) How can I unlock the app with my fingerprint?](#user-content-faq1)
* [(2) Why is "Automatically backup on new entries" grayed out in the settings?](#user-content-faq2)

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