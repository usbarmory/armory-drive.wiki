Binary releases
---------------

F-Secure provides [binary releases](https://github.com/f-secure-foundry/armory-drive/releases)
for the Armory Drive firmware.

The binary release includes the `armory-drive-install` tool which provides
interactive upgrade of all installation modes and is the recommended way to
upgrade the Armory Drive firmware.

The installer, as well as the device itself when receiving an update of F-Secure signed releases, authenticates
all OTAs through [tamper-evident logs](https://github.com/f-secure-foundry/armory-drive-log)
powered by Google [transparency](https://transparency.dev/) framework.

Alternatively *only users of F-Secure signed releases or unsigned releases* can
use the [following procedure](https://github.com/f-secure-foundry/armory-drive#firmware-update).

Pairing mode
------------

To set the Armory Drive firmware in pairing mode, which is required to perform firmware updates,
simply use it, attached to your host, without a micro SD card inserted.
