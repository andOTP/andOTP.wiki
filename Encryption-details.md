## Encrypted data files

1. Randomly generated key `K1` and `IV` used to encrypt data files
2. Store `K1` encrypted using a second key `K2` with the following two options:
   1. Randomly generated `K2` stored in the Android KeyStore (*fully implemented*)
   2. Key `K2` generated from a user-defined password `PW` and a randomly generated salt `S` (*see TODO below*)
3. `IV` is stored with the encrypted data files (prepended)

## Generation of `K2` from a password

1. Use [PBKDF2](http://en.wikipedia.org/wiki/PBKDF2) to generate a temporary key `Ktmp` from `PW` and `S`
2. Split `Ktmp` into two single keys `K2'` and `K3`
3. Use `K2'` as seed to generate `K2`
4. Store `K3` and `S` in the preferences

## Validation of the password

1. Use [PBKDF2](http://en.wikipedia.org/wiki/PBKDF2) to generate a temporary key `Ktmp` from the entered password and the stored salt `S`
2. Split `Ktmp` into two single keys `K2'` and `K3`
3. Compare `K3` to the stored value
4. Use `K2'` as seed to generate `K2`
5. Use the generated `K2` to decrypt `K1`

**Never store `K2'` directly!**

# TODO (target v0.4.0)

- [x] Implement function to generate `K2'` and `K3` from a password
- [x] Implement function to verify an entered password against `K3` and return `K2'`
- [x] Add functions to automatically migrate from the old SHA256-based password store to the new [PBKDF2](http://en.wikipedia.org/wiki/PBKDF2)-based one
- [ ] Add functions to generate `K2` from `K2'`
- [ ] Add an option for the user to switch from the default KeyStore-based storage to the password based one