This is a short summary of the backup encryption used for the password protected backups since version 0.6.3.
Below you can find some details about the encryption method, key derivation and the dataformat of the backups.

# Encryption method

* AES/GCM/NoPadding
* Random 12 byte IV (newly generated each time)
* 256 bit key

# Key derivation

* PBKDF2 with HMAC-SHA1
* Random iterations (new random number each h time)
* Random 16 byte salt (newly generated each time)

# Data format

Binary data, simple ByteArray of all important parameters:

`[PBKDF2 iterations (4 bytes, Int32)] + [PBKDF2 salt (16 bytes)] + [AES IV (12 bytes)] + [Encrypted payload]`

**Important**: Javas ByteBuffers are Big Endian by default, so the Int32 storing the iterations is Big Endian as well!

