JSON Array of the 2FA accounts in the following format:

`{
"secret":"<Base32 encoded secret>", 
"issuer":"<String>",
"label":"<String>",
"digits":<Int (default: 6)>,
"type":"<TOTP, HOTP or STEAM>",
"algorithm":"<SHA1, SHA128 or SHA256>",
"thumbnail":"<String (optional)>",
"last_used":<Int (Unix timestamp, optional)>,
"used_frequency":<Int (optional)>,
"period":<Int (default: 30)>,
"tags":<JSON Array of Strings (optional)>
}`