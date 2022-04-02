1. download the Ubuntu image from here: https://ubuntu.com/download/raspberry-pi
   - here will use Ubuntu 21.10 as an example: ubuntu-21.10-preinstalled-desktop-arm64+raspi.img.xz
2. install rpi-imager as described here: https://www.raspberrypi.com/software/
   - `$ sudo apt install rpi-imager `
   - dd should work here as well
3. install the Ubuntu 21.10 images to the sdcard disk
   - For `Operating System`, select "Use custom", and then select the file downloaded
   - click the write button, and update the sdcard disk
   - In the settings, you could enable more feature, like enabling ssh, setting user name password, wifi, timezon, keyboard, etc
4. boot the RaspberryPi4 board with the updated sdcard