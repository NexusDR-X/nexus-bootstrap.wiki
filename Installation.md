Transforming the standard Raspi OS image into the Nexus DR-X is a 3 part process. The majority of it is automatic. Before we get started, you need to decide whether you want to install the 32-bit or the 64-bit Raspi OS version. __I recommend the 32-bit version.__ It is the default version on the Raspberry Pi website and is appropriate for the most Nexus DR-X users. There's a discussion about this on the [Raspberry Pi News page](https://www.raspberrypi.com/news/raspberry-pi-os-debian-bullseye/). As of this writing, there is no compelling reason to choose the 64-bit version and in fact some 32-bit only apps have not been ported to the 64-bit version.

The remainder of this procedure assumes that you have assembled the [Nexus DR-X](http://wb7fhc.com/intro.html) board per the instructions and installed it and the Fe-Pi audio board onto your Pi. Don't forget to run the TRS jumpers from the Nexus DR-X board to the Fe-Pi audio board.

# Part 1: Download and Burn the RaspiOS Desktop Image to your microSD card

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
		
# Part 2: Raspi OS Desktop Setup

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
	
# Part 3: Nexus DR-X Setup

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
	