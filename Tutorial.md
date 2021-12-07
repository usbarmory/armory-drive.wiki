# F-Secure Armory Drive Tutorial

## Introduction

The [Armory Drive](https://www.f-secure.com/armory-drive) from [F-Secure Foundry](https://foundry.f-secure.com)
provides a pocket encrypted drive solution based on the [USB armory Mk II](https://github.com/f-secure-foundry/usbarmory/wiki).

It allows one-tap unlock of a microSD backed encrypted USB drive through
its companion [F-Secure Armory Drive iOS app](https://apps.apple.com/us/app/f-secure-armory-drive/id1571708524) over Bluetooth.

See the [detailed specifications](https://github.com/f-secure-foundry/armory-drive/wiki/Specifications)
for full explanation of the security model.

[![Watch the video](https://img.youtube.com/vi/Sv2wdVkp03A/hqdefault.jpg)](https://youtu.be/Sv2wdVkp03A)

## Installation

The Armory Drive firmware is meant to be executed on the
[USB armory Mk II](https://github.com/f-secure-foundry/usbarmory/wiki),
see the following [purchasing information](https://github.com/f-secure-foundry/usbarmory/wiki#purchasing).

The [F-Secure Armory Drive iOS app](https://apps.apple.com/us/app/f-secure-armory-drive/id1571708524) must be
installed on your mobile device.

* [Latest firmware release](https://github.com/f-secure-foundry/armory-drive/releases/latest)
* [Latest iOS app release](https://apps.apple.com/us/app/f-secure-armory-drive/id1571708524)

The Armory Drive firmware can be installed and upgraded by the Armory Drive
installer (`armory-drive-install` found in all releases).

## Step 1: Pairing

If the USB armory already contains a microSD card, remove it.

On your mobile phone, start the [F-Secure Armory Drive iOS app](https://apps.apple.com/us/app/f-secure-armory-drive/id1571708524):

![image-20201013140540844](images/image-20201013140540844.png)

Click on the `pair armory` button:

![image-20201013141713837](images/image-20201013141713837.png)

Click on the `continue` button twice, then on `Scan QR-code`:

<img src="images/step-1.png" width="170"> <img src="images/step-2.png" width="170"> <img src="images/step-3.png" width="170">

On your computer, plug the USB armory and a new `F-Secure` disk should appear:

![image-20201013143550454](images/image-20201013143550454.png)

Open the file named `QR.PNG` and scan it with your phone.

![image-20201013143640996](images/image-20201013143640996.png)

Your phone should now display the following screen:

![image-20201013143808156](images/image-20201013143808156.png)

As instructed, you can now unplug the USB armory and insert a microSD card.

## Step 2: Preparing the microSD card for its first usage

Every time a new pairing is complete the encryption key material is refreshed,
therefore the microSD card needs to be initialized at the first unlock, through the
USB armory device.

**/!\ The content of the microSD card will be erased, make sure to backup any important files before continuing.**

Formatting the microSD card can be accomplished by plugging in the USB armory in your computer and pressing the `LOCKED` button, to unlock it for the first time, in the USB armory application on your phone:

![image-20201013144713031](images/image-20201013144713031.png) >  ![image-20201013144821828](images/image-20201013144821828.png)

Your computer should offer you an option to format the disk.

### macOS

The following prompt will appear on first unlock, click the `Initialise...`
button.

![image-20201013144948000](images/image-20201013144948000.png)

> :warning: only on macOS versions before Big Sur, due to a macOS bug, the `Initialise...` might not work.
> In such cases the `Disk Utility` program must be invoked manually.

![image-20201013145157395](images/image-20201013145157395.png)

Select the `F-Secure` disk and click the `erase` button:

![image-20201013152255164](images/image-20201013152255164.png)

You can leave the default options or select `MS-DOS (FAT)` to have Windows compatibility. Click on `Erase` to run the formatting.

![image-20201013152644404](images/image-20201013152644404.png)

Wait for the completion of the format operation:

![image-20201013152730239](images/image-20201013152730239.png)

A new `F-Secure` disk should appear:

![image-20201013150128586](images/image-20201013150128586.png)

You can now drag and drop files to your encrypted drive. When you are done, eject the disk:

![image-20201013150242119](images/image-20201013150242119.png)

On your phone, the armory should lock itself automatically.

The armory can be also locked manually at any time either through the mobile
application or by simply detaching it, though it is always recommended to simply eject the
drive from the OS. When detaching it without safe removal (e.g. eject) the same common recommendations
of standard drives apply, data loss or corruption might happen if write operations are being performed.

## Normal operation

A paired Armory Drive, with an initialized microSD card, can be used as any USB drive while unlocked through the mobile application.

To lock the drive simply eject it from your OS, alternatively it can be locked from the mobile application or unplugged (not recommended as data loss or corruption might happen).

## Face ID & Passcode authentication

The application supports Face ID or passcode authentication for the unlock operation, if undesired it can be disabled in the `Info` section of the mobile application.

## Backup

Your data can be lost without proper care or backup, make sure to read the [FAQ](https://github.com/f-secure-foundry/armory-drive/wiki/Frequently-Asked-Questions-(FAQ)) and specifically the following items:

* [What happens if I lose or break my phone?](https://github.com/f-secure-foundry/armory-drive/wiki/Frequently-Asked-Questions-(FAQ)#what-happens-if-i-lose-or-break-my-phone)
* [What happens if I lose or break the USB armory?](https://github.com/f-secure-foundry/armory-drive/wiki/Frequently-Asked-Questions-(FAQ)#what-happens-if-i-lose-or-break-the-microsd-card)
* [What happens if I lose or break the microSD card?](https://github.com/f-secure-foundry/armory-drive/wiki/Frequently-Asked-Questions-(FAQ)#what-happens-if-i-lose-or-break-the-microsd-card)

In case data loss is a concern, carefully review the available recovery options to plan ahead.
