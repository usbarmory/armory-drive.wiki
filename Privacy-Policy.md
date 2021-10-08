# F-Secure Armory Drive

## Privacy Policy

The [F-Secure Armory Drive iOS app](https://apps.apple.com/us/app/f-secure-armory-drive/id1571708524)
does not share any personal information or key material outside your phone or
phone backups (if enabled for the application).

The application locally stores (e.g. on your device) the required keys to
securely communicate with the USB armory as well as your personal Key
Encryption Key (KEK) which is randomly generated at each pairing with the USB
armory.

In all cases the F-Secure Armory Drive iOS application:

  * Does not store or have access to your USB armory protected encrypted data.

  * Holds a Key Encryption Key (KEK) which, on its own, does not allow to decrypt
    your data as it can do so only in combination with the uniquely paired USB
    armory device.

The local device storage for cryptographic key material is done using
[iOS Keychain services](https://developer.apple.com/documentation/security/keychain_services)
to releases data to the application only when your device is unlocked.

When iCloud backup is enabled then the [iCloud security model](https://support.apple.com/en-us/HT202303)
applies.

A summary of all cryptographic key material can be found in the
[API Specifications](https://github.com/f-secure-foundry/armory-drive/wiki/Specifications).
