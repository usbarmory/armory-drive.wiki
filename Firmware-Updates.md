First time installation
-----------------------

F-Secure provides [binary releases](https://github.com/f-secure-foundry/armory-drive/releases)
for the Amory Drive firmware.

The binary release includes the `armory-drive-installer` to guide through
initial installation of such releases and Secure Boot activation.

Firmware updates
----------------

The firmware update procedure is meant to be used on USB armory devices which
are already running Armory Drive firmware.

  1. Download file `armory-drive.ota` from the [latest binary release](https://github.com/f-secure-foundry/armory-drive/releases/latest)
  2. If the USB armory contains an SD card, remove it.
  3. Plug the USB armory.
  4. An "F-Secure" disk volume should appear.
  5. Rename `armory-drive-signed.ota` to "UA-DRIVE.ota".
  6. Copy "UA-DRIVE.ota" to the "F-Secure" disk.
  7. Eject the "F-Secure" disk.
  8. The white LED should turn on and then off after the update is complete.
  9. Put the SD card back in.
