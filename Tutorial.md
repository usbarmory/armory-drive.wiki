# F-Secure Armory Drive Tutorial

## Introduction

The Armory Drive solution from F-Secure provides a pocket encrypted
drive solution based on the [USB armory Mk II](https://github.com/f-secure-foundry/usbarmory/wiki).

It allows one-tap unlock of a microSD backed encrypted USB drive through
its [companion iOS appication](FIXME) over Bluetooth.

See the [detailed specifications](https://github.com/f-secure-foundry/armory-drive/wiki/Specifications)
for full explanation of the security model.

The Armory Drive firmware is meant to be executed on the
[USB armory Mk II](https://github.com/f-secure-foundry/usbarmory/wiki),
see the following [purchasing information](https://github.com/f-secure-foundry/usbarmory/wiki#purchasing).

## Step 1: Pairing

If the F-Secure Armory already contains an SD card, remove it.

On your mobile phone, start the F-Secure Armory application:

![image-20201013140540844](images/image-20201013140540844.png)

Click on the `pair armory` button:

![image-20201013141713837](images/image-20201013141713837.png)

Click on the `continue` button twice, then on `Scan QR-code`:

![image-20201013142149643](images/image-20201013142149643.png)![image-20201013142817371](images/image-20201013142817371.png)![image-20201013143108754](images/image-20201013143108754.png)

On your computer, plug the F-Secure Armory and a new drive `F-Secure` should appear:

![image-20201013143550454](images/image-20201013143550454.png)

Open the file named `QR.PNG` and scan it with your phone.

![image-20201013143640996](images/image-20201013143640996.png)

Your phone should now display the following screen:

![image-20201013143808156](images/image-20201013143808156.png)

As instructed, you can now unplug the F-Secure Armory and insert an SD card.

## Step 2: Preparing the SD card for its first usage

Every time a new pairing is complete the encryption key material is refreshed,
therefore the SD card needs to be initialized at the first unlock, through the
F-Secure Armory device.

**/!\ The content of the SD card will be erased, make sure to backup any important files before continuing.**

Formatting the SD card can be accomplished by plugging in the F-Secure Armory in your computer and pressing the `LOCKED` button, to unlock it for the first time, in the F-Secure Armory application on your phone:

![image-20201013144713031](images/image-20201013144713031.png) >  ![image-20201013144821828](images/image-20201013144821828.png)

Your computer should offer you an option to format the drive.

### macOS

The following prompt will appear on first unlock, click the `Initialise...`
button.

![image-20201013144948000](images/image-20201013144948000.png)

> :warning: only on macOS versions before Big Sur, due to a macOS bug, the `Initialise...` might not work.
> In such cases the `Disk Utility` program must be invoked manually.

![image-20201013145157395](images/image-20201013145157395.png)

Select the `F-Secure Armory Media` disk and click the `erase` button:

![image-20201013152255164](images/image-20201013152255164.png)

You can leave the default options or select `MS-DOS (FAT)` to have Windows compatibility. Click on `Erase` to run the formatting.

![image-20201013152644404](images/image-20201013152644404.png)

Wait for the completion of the format operation:

![image-20201013152730239](images/image-20201013152730239.png)

A new drive `F-Secure Armory Media` should appear:

![image-20201013150128586](images/image-20201013150128586.png)

You can now drag and drop files to your encrypted drive. When you are done, eject the drive:

![image-20201013150242119](images/image-20201013150242119.png)

On your phone, the armory should lock itself automatically.

The armory can be also locked manually at any time either through the mobile
application or by simply detaching it. When detaching it without safe removal
(e.g. eject) the same common recommendations of standard drives apply, data
loss or corruption might happen if write operations are being performed.

# FAQ

*How does the F-Secure Armory protect my data?*

The F-Secure Armory encrypted the SD card contents using hardware accelerated
AES-128-CBC full disk encryption.

Encryption keys are freshly created at each pairing using the device True
Random Number Generator, to protect Bluetooth communication with mutual
authentication and SD card contents.

The SD card encryption key is derived from the combination of:

  * Mobile phone generated and stored key, communicated with mutually
    authenticated and encrypted Bluetooth communication at each unlock.

  * F-Secure Armory device hardware key.

This guarantees that the SD card contents can be unlocked only with the right
combination of F-Secure Armory device and unlocked paired mobile phone.

*The F-Secure Armory drive name does not match the one I see in the mobile app!*

This is normal, the drive name is arbitrary and like any disk drive it can be
changed arbitrarily by the user when formatting it.

The identifier seen in the mobile app on the other hand is fixed and relates to
the device Bluetooth interface.

*Can I use the F-Secure Armory on an iPad?*

Absolutely! But you will need another computer to format the SD card if it's the first usage, as  iPadOS does not offer the possibility to format peripherals.

*Can I pair the F-Secure Armory a second time?*

Yes, but the pairing process will generate new encryption keys, which means the current SD card content will be lost.

*What happens if I lose or break my phone?*

On iOS, if the iCloud keychain is enabled, the application and its settings will be restored automatically.

In other cases, a manual procedure to export the recovery QR code is available.  

If you have a backup of the recovery QR code, you can use the `Recovery from QR code` function from from the `Info` screen:

![image-20201013154554002](images/image-20201013154554002.png)

If you don't have a backup of the recovery QR code, the content of the SD card is lost.

*What happens if I lose or break the F-Secure Armory?*

The content of the SD card is lost.

*What happens if I lose or break the SD card?* 

The content of the SD card is lost.

*What is the firmware technology running on the F-Secure Armory device?* 

The F-Secure Armory device firmware is a bare metal unikernel written in F-Secure own
[TamaGo](https://github.com/f-secure-foundry/tamago) framework.

This open source framework allows powerful and secure firmware to be created
with minimal attack surface and dependencies, solely using a high-level memory
safe programming language (Go).
