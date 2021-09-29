Firmware Transparency
---------------------

F-Secure provides [binary releases](https://github.com/f-secure-foundry/armory-drive/releases)
for the Armory Drive firmware, all releases include the `armory-drive-install` tool which provides
interactive upgrade of all installation modes. 

The installer and firmware work together through a combination of Secure Boot
and Firmware Transparency frameworks to authenticate firmware updates.

Secure boot allows firmware authentication with burned in read-only public keys
as well as confidential configuration storage with device specific hardware
keys.

Firmware Transparency enables the installer and the device to authenticate
all updates through [tamper-evident logs](https://github.com/f-secure-foundry/armory-drive-log)
powered by Google [transparency](https://transparency.dev/) framework.

The following table summarizes the firmware authentication options supported
by the installer.

| Secure Boot        | Firmware Transparency |
|--------------------|-----------------------|
|           disabled | Yes                   |
| with F-Secure keys | Yes                   |
| with user own keys | No                    |

All the published Armory Drive firmware
[releases](https://github.com/f-secure-foundry/armory-drive/releases) are
signed with the F-Secure Armory Drive firmware private key, each release is also appended to a
[publicly verifiable log](https://github.com/f-secure-foundry/armory-drive-log).

The authenticity of each release is verified with the corresponding F-Secure Armory Drive
firmware public [key](https://github.com/f-secure-foundry/armory-drive-log/blob/master/keys/armory-drive.pub).

Threat model
------------

In case a malicious actor gains access to the Armory Drive firmware private key a
compromised release of Armory Drive firmware would be published, or delivered by
other means, to users.

Such malicious release would be installed by the user without any warning: all
the signature verifications performed during installation or upgrade will
succeed.

To counteract such potential attacks the Armory Drive firmware and the Armory
Drive installer implement Firmware Transparency, in a similar manner to
[Certificate Transparency](https://en.wikipedia.org/wiki/Certificate_Transparency).

The publicly verifiable log allows users to verify that the copy of the
firmware their are retrieving is identical to the one of all other users.

The verification is performed by the Armory Drive installer on the downloaded
firmware and also by the on-device Armory Drive firmware during the upgrade
procedure.

This also means that no releases can be published silently as a release is not
valid if it has not been published in the log.

The installer is not subject of this verification, however it is published with
GitHub verified releases and its source code is available and reproducible
(just like the Armory Drive firmware) from the [armory-drive
repository](https://github.com/f-secure-foundry/armory-drive).
