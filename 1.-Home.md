# About

Version 20211219.0

Welcome to the Nexus DR-X Software Wiki. This site consists of various repositories containing software specifically for the Nexus DR-X Raspberry Pi hat. The Nexus DR-X is designed to interface a Raspberry Pi to 1 or 2 amateur radios. Budd Churchward, WB7FHC, designed and built the Nexus DR-X. Visit the [official Nexus DR-X website](http://wb7fhc.com/index.html) for more information about the Nexus DR-X board. 

This wiki contains instructions on how to install the standard Raspberry Pi OS "Bullseye" software and overlay onto that the various packages, scripts and configuration files needed to make the Raspberry Pi work with the Nexus DR-X board and the associated Fe-Pi sound card. The Fe-Pi sound card is available as part of the Nexus DR-X kit available from the [official Nexus DR-X website](http://wb7fhc.com/index.html).

NOTE: New Version as of December 19, 2021. The [README for the previous version is here](archive/README-archive-20201212.md).

Author: Steve Magnuson, AG7GN

# Prerequisites

- Raspberry Pi 3B, 3B+ or 4B.  A 4B with any amount of RAM is fine.
- Budd Churchward's ([WB7FHC](http://wb7fhc.com/index.html)) excellent [Nexus DR-X kit](http://wb7fhc.com/intro.html) board. 
- Fe-Pi Audio Z Version 2 sound card. (Order it with the [Nexus DR-X kit)](http://wb7fhc.com/about-the-fe-pi.html)
- 16GB (minimum) MicroSD card ([a 32GB card is optimal; larger cards are OK](https://www.tomshardware.com/best-picks/raspberry-pi-microsd-cards)). I've found that the [SanDisk 32GB Extreme PLUS microSDHC](https://www.officedepot.com/a/products/225929/SanDisk-Extreme-PLUS-microSDHC-Memory-Card/) is very fast and reliable. Samsung and SanDisk are among the most reliable cards. 
- OPTIONAL: Speakers attached to Pi's built-in audio jack or an HDMI monitor with speakers if you want to monitor the radio's TX and/or RX or use Fldigi's audio alerts feature

# Changes since the previous version

- The installation process has changed with this release. There is no longer a unique image for the Nexus DR-X. Instead, you'll install the official RaspiOS image and download and run a script that will add the additional packages, scripts and other files that enable the Fe-Pi sound card and the Nexus DR-X hat to work.
- A special package repository for the Nexus DR-X is enabled for many common ham radio applications built for the Nexus DR-X. 
- The Bullseye OS release contains significant changes over the previous Buster release. If you are using a version of the Nexus DR-X prior to 20201212 (click __Raspberry > Hamradio > Nexus Release Info__ to see your version), upgrading is recommended. Scripts and other files  for versions older than this new Bullseye release will not be updated.

# Features

- Uses the latest stable Debian 11 "Bullseye" Raspberry Pi OS (32 or 64-bit)
- Fldigi, Flmsg, Flamp, Flarq will be installed and minimally configured to use [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/) and 1 or 2 radios.  
- Flrig is installed and configured for use with 1 or 2 radios, but it is not visible on the __Hamradio__ menu by default.  See the [Customize the Main Menu](#customize-the-main-menu) section for information on customizing the menu and enabling these applications.
- Direwolf is installed and configured for use with [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/).
- There are menu items to toggle on and off TX and RX audio monitoring.  This only works if you have speakers connected to your Pi's built-in audio jack or your HDMI monitor has speakers.
- Recognizes and enables a DS3231 Real Time Clock module, if installed. This module is included as part of the Nexus DR-X kit.
- A script is installed and enabled to restart or shutdown the Pi if the pushbutton on the board is pressed (DigiLink Rev __DS__ or [Nexus DR-X](http://wb7fhc.com/intro.html) boards only).  
	- If the button is pressed for 2 <= *t* < 5 seconds then released, the Pi will reboot.  
	- If the button is pressed for *t* >= 5 seconds then released, the Pi will shutdown. 
		- Note that newer versions of the Nexus DR-X have an LED that turns on when the button is pressed for 2 <= *t* < 5 and turns off again when the button continues to be pressed for *t* >= 5 to give you a visual cue as to when to release the button to reboot or shutdown.			  
		- Older "DigiLink" boards (prior to the [Nexus DR-X](http://wb7fhc.com/intro.html)) must have the GPIO jumper installed in the '26' position for this to work.  If you want to use GPIO 13 or 6 instead (by moving the DigiLink GPIO jumper), you can edit the `/usr/local/bin/shutdown_button.py` file and set the `use_button` variable to 13 or 6 respectively.  The [Nexus DR-X](http://wb7fhc.com/intro.html) board is hard wired to GPIO 26 for this purpose and cannot be changed.
- Watchdog service is enabled.  If the Pi locks up, it *should* automatically reboot within 10 seconds.
- Includes a GUI called the "Nexus Updater" (or just "Updater") at __Raspberry > Hamradio > Nexus Updater__ to make it easier to install and update various ham applications.
- Supports bootup user scripting based on the lever positions of the piano switch on the [Nexus DR-X](http://wb7fhc.com/intro.html) board.  A sample user script is in `/home/pi/pianoX.sh.example`.  Here's more information about [how it works](https://github.com/AG7GN/hampi-utilities/blob/master/README.md#check-piano-script).

# A Special Note for Users of Previous Nexus Images

__Please update your Fldigi *and* pat apps to the latest versions using the Updater and make sure they work correctly before doing the home folder backup as described here.__

If you're already running an earlier version of the Nexus image, you have a tool available that allows you to back up the contents of your home folder to a USB stick/drive. It's located at __Raspberry > Hamradio > Backup/Restore Home Folder__. Use it to make a copy of your home folder prior to following the rest of this procedure. Then, once you're running the new image, install the __nexus-backup-restore__ script using the Updater (__Raspberry > Hamradio > Nexus Updater__) and run __Raspberry > Hamradio > Backup/Restore Home Folder__
and follow the instructions to restore the contents of your home folder from your USB stick/drive to the new image. This allows you to have your Fldigi setup, macros, etc, and other ham apps configuration on your new image without having to configure everything again.

It is especially important the you update __pat__ on your current version, and make sure you run it at least once *before* running your backup. 
- Open a Terminal and run:


This is because as of __pat__ version 0.12, the locations of the configuration, mailbox and log folders have changed. Running __pat__ right after upgrading it will move your existing __pat__ files to the new locations. Then, when you restore on the Bullseye image, your files should be in the correct locations.



