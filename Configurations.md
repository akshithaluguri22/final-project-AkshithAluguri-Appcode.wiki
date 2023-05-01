# WI-FI

### Steps to setup Wi-Fi on Buildroot:
 
1. Build a default configuration of Build root for raspberry pi (3/4) with glibc toolchain.
``` 
which can be done by -> make menuconfig(inside buildroot) > toolchain > C library > glibc 
```
Note: If you already Built the image with c library configuration(uClibc-ng) you should first clean the build and then build it again after changing. Clean build is specified [HERE](https://github.com/akshithaluguri22/final-project-AkshithAluguri-Appcode/wiki/Configurations#clean-build).

2. Change the /dev management to Dynamic using devtmpfs + mdev
```
which can be done by -> System Configuration > /dev management > Dynamic using devtmpfs + mdev
```
3. Set the path to rootfs_overlay in System configuration and create a folder in base external
```
which can be done by -> System Configuration > Root filesystem overlay directories > ../base_external/rootfs_overlay 
```
4. Select the Wi-Fi firmware to include it in Build root
which can be done by -> Target packages > hardware handling > Firmware > rpi-wifi-firmware or brcmfmac-sdio-firmware-rpi-wifi(under brcmfmac-sdio-firmware-rpi) 

5. Select the wpa_supplicant and others under it.
which can be done by -> Target packages -> Networking applications -> wpa_supplicant.
and select nl80211 support, autoscan, wpa_passphrase binary.

6. Add dhcpcd package
which can be done by -> Target packages -> Networking applications -> dhcpcd 

7. For SSH support add dropbear package
which can be done by -> Target packages -> Networking applications -> dropbear 

8. Make sure ifupdown scripts is selected in Networking applications.

9. Set up the necessary files in rootfs_overlay directory as below to setup the wlan0 interface on raspberry pi. 
![image](https://user-images.githubusercontent.com/51955220/234746084-66a91099-a92b-4eba-b3c9-b2babbae3c64.png)

-> Check this for [reference](https://github.com/cu-ecen-aeld/final-project-akshithaluguri22/commit/38c40bdd80d2c051e11bd4c4c6c3b97de463cd8e#diff-997cdeaf71e7cdb9ccb1068eda56c366fb8eb11f2ebdd609740fd284e0795e9d) 

-> Change the Wifi details in the wpa_supplicant.conf file with corresponding SSID, passsword and passkey management. 

10. Build the Image using the make or ./build.sh

11. Burn the sdcard.img to the raspberry pi. 

12. Once the raspberry pi boots up, WiFi is connected automatically. You can check if the Wi-Fi is connected using "ifconfig" or "ping" commands.

### Common Issues and debug steps:

1. After startup see if the brcmfmac package is loaded. by using command: lsmod

2. if brcmfmac is not laoded you can load it by modprobe brcmfmac. and then do command: [PATH TO S40network] restart (exmaple: /etc/bin/S40network restart) to restart your network.

3. ifup wlan0 and ifdown wlan0 can be used to turn on WiFi on or off.

4. To connect to SSH from Laptop you can use: <RPi_username>@<IP_ADDRESS>

5. If the Raspberry pi connects to Wifi IP_Address can be found by command : ifconfig by using a display.

6. Without display You can use an [Advanced IP address Scanner](https://www.advanced-ip-scanner.com/) to check the IP address of the devices that are connected to your WiFi. Then connect through SSH.

### Clean Build:

1. Create a file "clean.sh" with 
```
#!/bin/bash
make -C ./buildroot distclean
```
in your root directory, and run it. 

2. If a perfectly clean build is needed with new configuration. Delete the configuration files, so that it can create new configuration file. These are at /base_external/configs (ex: aesd_rpi_defconfig) and /buildroot/.config.


# MQTT

### Steps to setup MQTT on Buildroot: [MQTT](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/MQTT-Python-Example)

# I2C

### Steps to setup I2C on Buildroot: [I2C](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints#i2c)