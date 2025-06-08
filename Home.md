# Pwnagotchi
A Pwnagotchi is a Raspberry Pi powered AI WiFi sniffing tool, that learns over time how to be most effective at capturing WiFi handshakes.

# Raspberry Pi
Raspberry Pi (/paɪ/) is a series of small single-board computers (SBCs) developed in the United Kingdom by the Raspberry Pi Foundation in association with Broadcom. Since 2013, Raspberry Pi devices have been developed and supported by a subsidiary of the Raspberry Pi Foundation, Raspberry Pi Ltd.


# Step 1 Installing
## How to choose which image to install
### Raspberry Pi 0W
The Raspberry Pi 0W is a single core board, it is a 32-bit device.
Make sure you download the [latest](https://github.com/recursive-bot/Pwnagotchi/releases/download/Pwnagotchi/pwnagotchi-2.9.5.3-32bit.img.zip) 32-bit image file.
## Raspberry Pi 02W, 3, 4 and 5
The Raspberry Pi 02W, 3, 4 and the 5 are multi-core boards, they are all 64-bit devices.
These can also run 32-bit software, but it is advised to use 64-bit software to make full use of the hardware.
Make sure you download the [latest](https://github.com/jayofelony/pwnagotchi/releases/latest) 64-bit image file.

## Flashing your image file
[![rpi-imager1.png](rpi-imager1.png)](https://www.raspberrypi.com/software/)


I advise to use RPi Imager as your flashing software.
Now you can click on `Choose OS`, and scroll down and click `Use custom`. Now select your downloaded image file.

![rpi-imager2.png](rpi-imager2.png)

After you have selected your image file, you can click `Choose storage`, select the SD card you wish to install the Pwnagotchi software on.

![rpi-imager3.png](rpi-imager3.png)

It will now ask if you wish to `EDIT SETTINGS` or otherwise. You should select `NO`. We do not want to use any custom settings, as they have already been correctly set in the image file. If you have set custom settings before, click `NO, CLEAR SETTINGS`.

**_Previous: [Home](https://github.com/jayofelony/pwnagotchi/wiki/) Next up: [Connect to your Pwnagotchi](https://github.com/jayofelony/pwnagotchi/wiki/Step-2-Connecting)_**
[Step 2 Connecting]

[Step 3 Configuration]

[Step 4 Customization]