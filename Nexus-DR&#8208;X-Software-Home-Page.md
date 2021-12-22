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

# Installation

Transforming the standard Raspi OS image into the Nexus DR-X is a 3 part process. The majority of it is automatic. Before we get started, you need to decide whether you want to install the 32-bit or the 64-bit Raspi OS version. __I recommend the 32-bit version.__ It is the default version on the Raspberry Pi website and is appropriate for the most Nexus DR-X users. There's a discussion about this on the [Raspberry Pi News page](https://www.raspberrypi.com/news/raspberry-pi-os-debian-bullseye/). As of this writing, there is no compelling reason to choose the 64-bit version and in fact some 32-bit only apps have not been ported to the 64-bit version.

The remainder of this procedure assumes that you have assembled the [Nexus DR-X](http://wb7fhc.com/intro.html) board per the instructions and installed it and the Fe-Pi audio board onto your Pi. Don't forget to run the TRS jumpers from the Nexus DR-X board to the Fe-Pi audio board.

## Part 1: Download and Burn the RaspiOS Desktop Image to your microSD card

You'll need another computer for this step (Windows or Mac or Linux). That computer will need to have a USB connected or built-in card reader into which you'll insert your microSD card. You'll use that computer to 'burn' the RaspiOS image to the microSD card. 
	
1. Download and Burn the image to the microSD card

	There are several ways to do this. I describe 2 easy ways here (there are others):
	- *METHOD 1 (Recommended for newbies):* The easiest way is to [download the Raspberry Pi imager](https://www.raspberrypi.com/software/) for your computer. Install it, run it, and follow the prompts.
	
		- When prompted to __Choose OS__, select __Raspberry Pi OS with desktop__ (recommended). You can choose __Raspberry Pi OS with desktop and recommended software__ (NOT recommended), but that image is much bigger (takes much longer to download and burn) and has many packages not needed for the Nexus DR-X. You don't need to separately download the image when you use this method. The Imager takes care of the download.
	
	- *METHOD2:* Alternatively, you can use [Balena's Etcher](https://www.balena.io/etcher/). Download and install it.
	
		- Download the [Raspberry Pi OS with desktop image from the Raspberry Pi website](https://www.raspberrypi.com/software/operating-systems/) (that will be the 32-bit version), then use Etcher to burn it to your microSD card.
		
			__TIP:__ I'm told by Windows Balena Etcher users that if you wait until AFTER you've selected the image to burn in Etcher to insert the microSD card into your PC, that Etcher will automatically select the microSD card as the destination. I have not tested this.
	
	- [64-bit version of RaspiOS Bullseye](https://downloads.raspberrypi.org/raspios_arm64/images/) for those who want it. Again, not all ham applications will work on the 64-bit version (yet).

1. Insert your microSD card with the RaspiOS Desktop image into your Raspberry Pi. 
1. Connect your Pi to a monitor, keyboard and mouse.
1. I recommend leaving your radio(s) disconnected from the Nexus DR-X board for the time being.
1. Apply 12VDC to the DC buck converter on your Nexus DR-X board. The Pi will boot to the Desktop.

	- The first time you boot, the image will automatically expand to the size of your microSD card after which your Pi will restart again. 
		
### Part 2: Raspi OS Desktop Setup

1. Bootup and Pi Wizard Setup 

	- Eventually, you'll see the Raspberry Pi desktop and you'll see this "Piwiz" window. This is the Raspi OS first-run startup wizard.
	
		![Piwiz start](images/piwiz01.png)
		
	- Click __Next__, then set location your information. For example:
	
		![Set location](images/piwiz02.png)
		
	- Click __Next__, then set your password:
	
		![Set password](images/piwiz03.png)
		
	- Click __Next__. If the taskbar on the desktop is partially hidden, check the box: 
	
		![Adjust screen](images/piwiz04.png)
		
	- Click __Next__. After a few moments, you'll see a list of WiFi networks your Pi found. Select and configure the WiFi password as desired. Click __Skip__ if you are using the wired ethernet port.
	
		![WiFi Setup](images/piwiz05.png)
		
	- At this point, your Pi should have Internet access.
		
	- Click __Next__ to see the __Update Software__ prompt:
	
		![Software Update Prompt](images/piwiz06.png)

	- Click __Next__ to update the software. This will take several minutes.
	
		![Software Update in progress](images/piwiz07.png)
	
		Eventually you'll see:
		
		![Software Update complete](images/piwiz08.png)
		
	- Click __OK__, then you'll see the __Setup Complete__ window:
	
		![Piwiz setup complete](images/piwiz09.png)
		
	- Click __Restart__. Your Pi will reboot.
	
### Part 3: Nexus DR-X Setup

This part of the installation will overlay the files needed to transform the Raspi OS into a functioning Nexus DR-X system.

1. After the Pi boots up, open a __Terminal__ window. 

	- Click the __Terminal__ icon in the top left corner of the taskbar.	
	
		![Open terminal](images/terminal01.png)
		
1.	OPTIONAL: Adjust terminal font size

	- The default terminal font is quite small. If you are having trouble seeing the text, click __Edit > Preferences__:

		![Terminal Preferences](images/terminal02.png)

		Then:
		- Select the __Style__ tab.
		- Click __Terminal Font__.
		- Click __+__ to increase size to __16__.
		- Click __Select__, then __OK__.

1.	Download and Run Nexus Bootstrap script (bootstrap part 1 of 2)

	- In the __Terminal__ window, enter this text exactly as shown here:
	
		`bash <(curl -sL "https://nexusdr-x.github.io/nexus-bootstrap/bootstrap0")`
		
		It should look like this:
		
		![Terminal bootstrap command](images/terminal03.png)
		
	- Press the __Enter__ key.
	
		This will download and run the Nexus DR-X bootstrap script (part 1 of 2). It will configure the the RaspiOS so it will work with the Fe-Pi audio card and the Nexus DR-X board and install additional packages and scripts. This will run for a minute or so.
	
		Upon completion, you'll see __Rebooting in 7 seconds...__ and then the Pi will reboot.
		
1. Auto-configuration of Desktop and Fldigi applications (bootstrap part 2 of 2)

	- The second bootstrap script will automatically run once the Pi has booted. You'll see this window:
	
		![Bootstrap part 2](images/bootstrap01.png)
	
	- Enter your __callsign__ and __name__, then click __OK__.
	
		__Don't__ touch your keyboard or mouse after you click OK! Wait until you see the __Nexus DR-X bootstrap complete__ window.
		
		During this phase, you'll see various Fldigi applications open and close on their own. This is part of the configuration process.
		
	- After a few minutes, you'll see:
	
		![Bootstrap complete](images/bootstrap02.png)
		
1. Customize Raspberry Pi Menus

	This step isn't strictly necessary, but I recommend doing this so your Pi's menus work best for you. Once you get the hang of using the Pi's __Main Menu Editor__, you can tweak the menus to your liking as you add additional applications to your Pi. If you don't want to customize the menus, just click __Close__ in the __Nexus DR-X bootstrap complete__ window and skip to the __Testing__ section below.
	
	- Click __Open Main Menu Editor__ (you can also select __Main Menu Editor__ from the __Raspberry > Preferences__ menu)
	
	- You'll see this window:
	
		![Menu 1](images/menu01.png)
	
	 	***CAUTION!*** The __Main Menu Editor__ has an irritating quirk. If you click __Cancel__, all the menu settings go back to default values! So ***DO NOT EVER click*** **Cancel even if you've made no changes to the menus!**
	
	- In the middle column, you can uncheck menus you don't want displayed. For example:
	
		![Menu 2](images/menu02.png)
		
	- You can move the __Hamradio__ menu item to the top of the list by selecting it and clicking __Move Up__ until it's at the top:
	
		![Menu 3](images/menu03.png)
		
	- You can select what's inside of each submenu. For example, click __Hamradio__ in the left column:
	
		![Menu 4](images/menu04.png)
		
	- Now in the middle column you can show or hide what's shown on the __Hamradio__ menu.
	
		You can insert separators (click __New Separator__) to partition parts of the menu and use the __Move Up__ and __Move Down__ buttons to move items around. For example:
		
		![Menu 5](images/menu05.png)

	- When you're done, click __OK__ (***NEVER*** __click CANCEL!__)	
	
	- The new menu layout takes effect immediately:
	
		![Menu 6](images/menu06.png)
		
	- Remember that you can edit your menu layout anytime at __Raspberry > Preferences > Main Menu Editor__.
	

## Testing

1. Connect your radio(s) to the left and/or right Mini-DIN-6 or RJ45 jack as desired. 
1. If you are using the Mini-DIN-6 jacks, adjust the 12/96 jumper(s) just behind the Mini-DIN-6 connectors to tell the Nexus DR-X that you want to use the 1200 or 9600 audio tap. You must also set your radio to use that same audio tap. If your radio doesn't ahve the 9600 audio tap feature, use the __12__ jumper setting on the Nexus DR-X board.
1. Power on your radio(s).
1. Run Fldigi (left or right radio) from __Raspberry > Hamradio__ menu and test.

## Operation

### VNC (Remote Operation)

- By default, the [VNC server](https://github.com/AG7GN/images/blob/master/README-Using_VNC_to_Operate_Remotely.md) is enabled on the Pi.  If you connect your Pi to your home WiFi or plug your Pi into an ethernet port on your home network and [install the VNC Viewer application](https://www.realvnc.com/en/connect/download/viewer/) on another PC or Mac or Chromebook also on your home network, you can connect to and control your new Pi using VNC Viewer from that PC or Mac or Chromebook.  
- Once the Pi has fully booted up, open VNC Viewer on your other computer and enter `nexus.local` into the address bar at the top of the VNC Viewer window, then press __Enter__.  Follow the instructions and login with Username __pi__ and the default password __changeme__.  

### Hostname

- Your Pi has a hostname of `nexusdr-x`. If you want to change it (recommended), run __Raspberry > Preferences > Raspberry Pi Configuration__. In the __System__ tab, enter the desired hostname. I recommend `nexus-callsign`, so for me it would be `nexus-ag7gn`. After you click __OK__, a reboot is required for the change to take effect.
	
## Nexus Software/Hardware Interface Information

### GPIO Pins

The Nexus DR-X Pi image and the Nexus DR-X board use the following GPIO pins (BCM numbering):

| GPIO Pin (BCM) | Purpose |
| :---: | :---: |
| 2 | I2C SDA for RTC and I2S audio device |
| 3 | I2C SCL for RTC and I2S audio device |
| 5 | Piano switch position 4 |
| 6 | Piano switch position 3 |
| 12 | PTT Left Radio |
| 13 | Piano switch position 2 |
| 14 | serial console UART TX |
| 15 | serial console UART RX |
| 18 | I2S bus clock for I2S sound device |
| 19 | I2S bus sync for I2S sound device |
| 20 | I2S sound device - audio in |
| 21 | I2S sound device - audio out |
| 23 | PTT Right Radio |
| 26 | Shutdown Button |
| 24 | Shutdown Button LED |
| 25 | Piano switch position 1 |

You can test PTT operation using `raspi-gpio` in the Terminal. For example, here's how to test PTT on the left radio (GPIO BCM pin 12):

- Set BCM pin 12 as output:

		raspi-gpio set 12 op
		
- Set BCM pin 12 state to high (PTT ON - *make sure you have an antenna connected to your rig if your radio is attached to the Pi*):

		raspi-gpio set 12 dh

- Set BCM pin 12 state to low (PTT OFF):

		raspi-gpio set 12 dl

These commands can also be used in scripts and in certain ham radio applications that allow scripting to control PTT.

## Fldigi Notes

### Customize the Fldigi Apps

As I mentioned earlier, for those of you who were running an earlier Nexus DR-X image, you can restore your backed-up home folder from the previous image and not have to set up Fldigi, etc. as described here.

1. In Fldgi: __Configure > UI > Operator__.  Note you have to do this for both the __Fldigi (Left Radio)__ *and* __Fldigi (Right Radio)__ menu items.

1. In Flmsg: __Config > Personal__ tab.  Note that you have to do this for both the __Flmsg (Left Radio)__ *and* __Flmsg (Right Radio)__ menu items.

1. See the [Nexus Audio](https://github.com/NexusDR-X/nexus-audio/blob/main/README.md) documentation about how Fldigi uses PulseAudio and the Fe-Pi, as well as information on how to set up audio alerts. Recent versions of Fldigi have changed the way aduio levels are depicted in the waterfall and signal displays sometimes making input audio appear too high when that may not be the case. 

### FSQ on Fldigi

See [KC9AD's notes on using FSQ](http://doutre.org/fsqNotes.txt).

## Direwolf Notes

If you want to use Direwolf as an AX25 TNC with or without the pat Winlink client, you can run __Raspberry > Hamradio > Direwolf TNC and pat GUI__. This application will allow you to configure Direwolf and pat using a GUI rather than editing text files. You can also monitor Direwolf and pat events. 

There's also a Direwolf APRS GUI at __Raspberry > Hamradio > Direwolf APRS GUI__. You can configure your Pi to be an APRS iGate and/or digipeater and optionally have it start automatically at boot up via the Nexus piano switches.

Some hams will want to use Direwolf in a way that these GUIs won't accomodate. [Please read these notes](https://github.com/NexusDR-X/images/blob/master/README-direwolf.md) if this applies to you.

## PulseAudio

The Nexus DR-X makes extensive use of PulseAudio for various applications. [See this README](https://github.com/NexusDR-X/nexus-audio/blob/main/README.md) for information about how it's set up in this image.

If you use an application that can use PulseAudio, start your application like this:
	
	PULSE_SINK=fepi-playback PULSE_SOURCE=fepi-capture name-of-application [arguments]

This will tell PulseAudio to use the Fe-Pi card for the sound for this application. The Fldigi suite of programs that you start via the Hamradio menu are already configured to do this.

## Bugs

Probably.  WATCH THIS SPACE.  I will post bug information and workarounds here.

## Annoyances

Things that aren't really bugs, but irritating nevertheless will be documented here.

### Disable Flrig trace logging

By default, newer versions of Flrig log to a trace file very second. That's not very good if you are using a Pi with a microSD card. Whenever you set up a new rig in FLRig, you must do what is described here. 

To disable this logging:

- In Flrig click __Config > Setup > Trace__ and make sure all items are __unchecked__ as shown here:

	![Disable trace logging in Flrig](images/flrig_trace.png)

- Close the window (click __x__ in upper right corner), then close Flrig *gracefully*: __File > Exit__ and then re-open Flrig.


## Related Information

[Nexus DR-X + PulseAudio: Adjusting Audio Levels](https://github.com/AG7GN/nexus-audio/blob/main/README.md)

[Configuring and Using Auto-HotSpot](https://github.com/AG7GN/images/blob/master/README-auto_hotspot.md)

[Operating Your Nexus "Headless"](https://github.com/AG7GN/images/blob/master/README-Using_VNC_to_Operate_Remotely.md)

[Direwolf Notes](https://github.com/AG7GN/images/blob/master/README-direwolf.md)


