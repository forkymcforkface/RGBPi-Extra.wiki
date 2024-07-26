Q: When I try to update it goes through all the steps but I cant get to the latest version after a reboot
-----------
A: Make sure you are using the latest version from this github. Go to settings in RGBPi-Extra and remove and reboot, delete the RGBPi-Extra folder and download the installer from this github

Q: I didn't uninstall rgbpi-extra before reflashing my SD card and now OS4 doesn't work. 
-----------
A: Your games.dat has systems in it that are not compatible with stock OS4. Go to your USB drive open the dats folder and delete games.dat, rescan for games. Also if you favorited games that come with the additional cores you will need to delete favs.dat or open the file and delete to specific game lines.

Q: I still have issues after uninstalling rgbpi-extra
-----------
A: You probably created a RetroArch config that is being used for a folder/core/rom. Go to your usb driver and remove any custom configs you created.

Q: How does this all work?
-----------
A: 
- RGBPi OS runs on Bullseye aarch64 
- It uses a [custom kernel driver](https://github.com/rtomasa/rpi-dpidac) for the GPIO output
- It uses a [custom retroarch build](https://github.com/rtomasa/RetroArch) with dynares driver built in, dynares gets the core fps and resolution and then adjusts a line in timings.dat, reinits the display which makes the the kernel driver framebuffer to match.


