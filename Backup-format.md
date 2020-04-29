The andOTP backup files are JSON files which contain just one JSON array of all accounts in the following format:

```
{
    "secret":"<Base32 encoded secret>",
    "issuer":"<String>",
    "label":"<String>",
    "digits":<Int (default: 6)>,
    "period":<Int (only for TOTP and STEAM, default: 30)>,
    "counter":<Int (only for HOTP)>,
    "type":"<TOTP, HOTP or STEAM>",
    "algorithm":"<SHA1, SHA256 or SHA512 (default: SHA1)>",

    "thumbnail":"<String (optional)>",
    "last_used":<Int (Unix timestamp, optional)>,
    "used_frequency":<Int (optional)>,
    "tags":<JSON Array of Strings (optional)>
}
```