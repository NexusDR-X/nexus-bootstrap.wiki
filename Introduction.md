# Operation

## VNC (Remote Operation)

- By default, the [VNC server](https://github.com/AG7GN/images/blob/master/README-Using_VNC_to_Operate_Remotely.md) is enabled on the Pi.  If you connect your Pi to your home WiFi or plug your Pi into an ethernet port on your home network and [install the VNC Viewer application](https://www.realvnc.com/en/connect/download/viewer/) on another PC or Mac or Chromebook also on your home network, you can connect to and control your new Pi using VNC Viewer from that PC or Mac or Chromebook.  
- Once the Pi has fully booted up, open VNC Viewer on your other computer and enter `nexus.local` into the address bar at the top of the VNC Viewer window, then press __Enter__.  Follow the instructions and login with Username __pi__ and the default password __changeme__.  

## Hostname

- Your Pi has a hostname of `nexusdr-x`. If you want to change it (recommended), run __Raspberry > Preferences > Raspberry Pi Configuration__. In the __System__ tab, enter the desired hostname. I recommend `nexus-callsign`, so for me it would be `nexus-ag7gn`. After you click __OK__, a reboot is required for the change to take effect.
	
# Nexus Software/Hardware Interface Information

## GPIO Pins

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

# Fldigi Notes

## Customize the Fldigi Apps

As I mentioned earlier, for those of you who were running an earlier Nexus DR-X image, you can restore your backed-up home folder from the previous image and not have to set up Fldigi, etc. as described here.

1. In Fldgi: __Configure > UI > Operator__.  Note you have to do this for both the __Fldigi (Left Radio)__ *and* __Fldigi (Right Radio)__ menu items.

1. In Flmsg: __Config > Personal__ tab.  Note that you have to do this for both the __Flmsg (Left Radio)__ *and* __Flmsg (Right Radio)__ menu items.

1. See the [Nexus Audio](https://github.com/NexusDR-X/nexus-audio/blob/main/README.md) documentation about how Fldigi uses PulseAudio and the Fe-Pi, as well as information on how to set up audio alerts. Recent versions of Fldigi have changed the way aduio levels are depicted in the waterfall and signal displays sometimes making input audio appear too high when that may not be the case. 

## FSQ on Fldigi

See [KC9AD's notes on using FSQ](http://doutre.org/fsqNotes.txt).

# Direwolf Notes

If you want to use Direwolf as an AX25 TNC with or without the pat Winlink client, you can run __Raspberry > Hamradio > Direwolf TNC and pat GUI__. This application will allow you to configure Direwolf and pat using a GUI rather than editing text files. You can also monitor Direwolf and pat events. 

There's also a Direwolf APRS GUI at __Raspberry > Hamradio > Direwolf APRS GUI__. You can configure your Pi to be an APRS iGate and/or digipeater and optionally have it start automatically at boot up via the Nexus piano switches.

Some hams will want to use Direwolf in a way that these GUIs won't accomodate. [Please read these notes](https://github.com/NexusDR-X/images/blob/master/README-direwolf.md) if this applies to you.

# PulseAudio

The Nexus DR-X makes extensive use of PulseAudio for various applications. [See this README](https://github.com/NexusDR-X/nexus-audio/blob/main/README.md) for information about how it's set up in this image.

If you use an application that can use PulseAudio, start your application like this:
	
	PULSE_SINK=fepi-playback PULSE_SOURCE=fepi-capture name-of-application [arguments]

This will tell PulseAudio to use the Fe-Pi card for the sound for this application. The Fldigi suite of programs that you start via the Hamradio menu are already configured to do this.

# Bugs

Probably.  WATCH THIS SPACE.  I will post bug information and workarounds here.

# Annoyances

Things that aren't really bugs, but irritating nevertheless will be documented here.

## Disable Flrig trace logging

By default, newer versions of Flrig log to a trace file very second. That's not very good if you are using a Pi with a microSD card. Whenever you set up a new rig in FLRig, you must do what is described here. 

To disable this logging:

- In Flrig click __Config > Setup > Trace__ and make sure all items are __unchecked__ as shown here:

	![Disable trace logging in Flrig](images/flrig_trace.png)

- Close the window (click __x__ in upper right corner), then close Flrig *gracefully*: __File > Exit__ and then re-open Flrig.


# Related Information

[Nexus DR-X + PulseAudio: Adjusting Audio Levels](https://github.com/AG7GN/nexus-audio/blob/main/README.md)

[Configuring and Using Auto-HotSpot](https://github.com/AG7GN/images/blob/master/README-auto_hotspot.md)

[Operating Your Nexus "Headless"](https://github.com/AG7GN/images/blob/master/README-Using_VNC_to_Operate_Remotely.md)

[Direwolf Notes](https://github.com/AG7GN/images/blob/master/README-direwolf.md)


