# WI-FI

This page describes how to setup Wi-Fi on Buildroot.

## Steps

1. Build a default configuration of Build root for raspberry pi (3/4) with glibc toolchain.
which can be done by -> make menuconfig(inside buildroot) > toolchain > C library > glibc 

2. Change the /dev management to Dynamic using devtmpfs + mdev
which can be done by -> System Configuration > /dev management > Dynamic using devtmpfs + mdev

3. Set the path to rootfs_overlay in System configuration and create a folder in base external
which can be done by -> System Configuration > Root filesystem overlay directories > ../base_external/rootfs_overlay 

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

-> Change the Wifi details in the wpa_supplicant.conf file with corresponding SSID, passsword and passkey management. 

10. Build the Image using the make or ./build.sh

11. Burn the sdcard.img to the raspberry pi. 

12. Once the raspberry pi boots up, WiFi is connected automatically. You can check if the Wi-Fi is connected using "ifconfig" or "ping" commands.

13. ifup wlan0 and ifdown wlan0 can be used to turn on WiFi on or off.  

# NOTE:
  After completing above setup, you might have some trouble logging into target(pi) via SSH.
You may be asked to provide password during ssh as shown below:

![image](https://user-images.githubusercontent.com/89766346/161404249-ae22d56a-05b6-44f1-90a9-dee639ca6b6f.png)

To resolve above issue, we must edit /etc/ssh/sshd_config as follows:
1. uncomment and change PermitRootLogin parameter to yes
2. uncomment and change PermitEmptyPasswords to yes

Now, execute "passwd" command in raspberry Pi and enter password as "root" and retype password again as "root".

Now, try logging into target (pi) via SSH as **root**, enter password also as **root**. You will successfully access the target.