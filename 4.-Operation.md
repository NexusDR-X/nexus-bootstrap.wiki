# VNC (Remote Operation)

- By default, the [VNC server](https://github.com/AG7GN/images/blob/master/README-Using_VNC_to_Operate_Remotely.md) is enabled on the Pi.  If you connect your Pi to your home WiFi or plug your Pi into an ethernet port on your home network and [install the VNC Viewer application](https://www.realvnc.com/en/connect/download/viewer/) on another PC or Mac or Chromebook also on your home network, you can connect to and control your new Pi using VNC Viewer from that PC or Mac or Chromebook.  
- Once the Pi has fully booted up, open VNC Viewer on your other computer and enter `nexus.local` into the address bar at the top of the VNC Viewer window, then press __Enter__.  Follow the instructions and login with Username __pi__ and the default password __changeme__.  

# Hostname

- Your Pi has a hostname of `nexusdr-x`. If you want to change it (recommended), run __Raspberry > Preferences > Raspberry Pi Configuration__. In the __System__ tab, enter the desired hostname. I recommend `nexus-callsign`, so for me it would be `nexus-ag7gn`. After you click __OK__, a reboot is required for the change to take effect.
	
