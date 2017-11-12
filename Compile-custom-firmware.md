These instructions will enable you to construct your own firmware for the Xiaomi Xiaofang camera. The firmware will not overwrite the kernel, but will overwrite the ROOTFS-R.

The firmware file "FIRMWARE_660R.bin" should be placed in the root of a FAT formatted sdcard. Holding the setup button for 10 seconds during powering-on the camera with the sdcard inserted.

# Prerequisites
* Sonix Virtual Appliance image
* Sonix SDK SN986 v1.60
* Assets package
* [optional] "USR SimpleConfig" from the AppStore to configure the camera

## extract the SDK
* Navigate to a directory: ```cd /root```
* Place the Sonix SDK in the folder "/root"
* Extract the sdk in /root: ```tar xvf /home/dev/SN986_1.60_QR_Scan_019a_20160606_0951.tgz```
* Navigate to the directory: ```cd /root/SN986_1.60_QR_Scan_019a_20160606_0951```
* Pick up the package "usb-wifi.tgz" from another SDK and overwrite in: "/root/SN986_1.60_QR_Scan_019a_20160606_0951.org/package/driver/"
* Unpack the SDK: ```./snx_unpack.sh```
* move the snx_sdk to the root: ```mv snx_sdk /snx_sdk```

## Replace unknown root password with password ismart12
* Edit the file: /snx_sdk/filesystem/rootfs/src/target/root/etc_default/shadow
* replace: ```root:$1$2368HyEJ$kwdhYsA4j0BOLLvdohThM1:10933:0:99999:7:::```
* with: ```root:rJ0FHsG0ZbyZo:17092:0:99999:7:::```

## Remove the default WPA_SUPPLICANT
* Remove: /snx_sdk/filesystem/rootfs/src/target/root/etc_default/wpa_supplicant.conf
* Remove: /snx_sdk/filesystem/rootfs/src/target/root/etc_default/Wireless/

## Remove eth0
* Edit the file: /snx_sdk/filesystem/rootfs/src/target/root/etc_default/network/interfaces
* Remove: 
```
# Configure Ethernet
auto eth0
iface eth0 inet dhcp
```

# Modify default configured nameserver
* Edit the file: /snx_sdk/filesystem/rootfs/src/target/root/etc_default/resolv.conf
* Replace contents with: ```nameserver 8.8.8.8```

# Modify rcS
* Edit the file: /snx_sdk/filesystem/rootfs/src/target/root/etc_default/init.d/rcS
* Remove the line: ```#modprobe rt3070sta```
* Remove the line: ```#modprobe rt5370sta```
* Uncomment the line: ```modprobe 8188eu```
* Replace the line: ```#insmod isp driver``` with ```modprobe sc2135```
* Uncomment the line: ```#modprobe snx_rtc```
* Uncomment the line: ```#modprobe snx_vb2```
* Uncomment the line: ```#modprobe snx_vc snx_vb2=1 snx_percent=0```
* Uncomment the line: ```#modprobe snx_vo```
* Uncomment the line: ```#modprobe snx_dhid```
* Uncomment the line: ```#hwclock -s```
* Uncomment the block:
```
#mkdir -p /tmp/record
#mount -t tmpfs tmpfs /tmp/record -o size=4m
#dd if=/dev/zero of=/tmp/record/record_fs bs=1024 count=4608
#losetup /dev/loop0 /tmp/record/record_fs
#mkfs.ext2 -q /dev/loop0
#mount -t ext2 /dev/loop0 /tmp/record
```

# Modify rc.local
* Edit the file: ```/snx_sdk/filesystem/rootfs/src/target/root/etc_default/init.d/rc.local```
* Uncomment the line for telnet: ```#telnetd```
* Uncomment the line for webserver: ```#boa -f /etc/boa/boa.conf```
* Uncomment the line for samba/cifs: ```#/usr/sbin/inetd```
* Uncomment the line: ```/bin/twowayaudio &```
* Uncomment the line: ```#start_module```
* Uncomment the block:
```
#mkdir -p /var/spool/cron/crontabs 
#cp /etc/web/cron.hourly /var/spool/cron/crontabs/root > /dev/null 2>&1
#crond
#echo 
```
* Uncomment the block:
```
#if [ -f /usr/bin/IspService ]; then
#	echo "Start isp tuning tool ..."
#	/usr/bin/IspService &
#	echo
#fi
```
* Comment out this line: ```snx_scan &```

## add sc2135 sensor support

### add sc2135 sensor to make menuconfig
* Edit the file: /snx_sdk/buildscript/driver_Kconfig
* Add:
```
config VIDEO_SENSOR_SC2135
	bool "SC2135"
 	default n
```

### Add sc2135 to sensor.list
* Edit the file: ```/snx_sdk/driver/video/ko/isp3/Makefile```
* Add:
```
ifdef CONFIG_VIDEO_SENSOR_SC2135
INS_SENSOR		+= sc2135
endif
```

### Place SC2135 binary files
* extract "sc2135.ko.gz" to: ```/snx_sdk/driver/video/ko/isp3/sensor/```
* extract "sc2135.ko.gz" to: ```/snx_sdk/driver/video/rootfs/lib/modules/2.6.35.12/kernel/drivers/```
* extract "IQ.bin.gz" to: ```/snx_sdk/driver/iq/ko/isp3/firmware/sc2135/```
* extract "IQ.bin.gz" to: ```/snx_sdk/driver/iq/rootfs/root/etc_default/firmware/sc2135/```

## Add a snx_isp.ko with support for sc2135
* Replace the file ```/snx_sdk/driver/video/ko/isp3/snx_isp.ko``` with the version from the assets to support the sc2135 optical sensor.

## Enable support for nvram
* Edit the file: ```/snx_sdk/filesystem/rootfs/src/target/root/etc_default/init.d/rcS```
* Add the line: ```modprobe snx_nvram```

## Add instructions for compilation of the wifi drivers
* Edit the file: ```snx_sdk/buildscripts/modules```
* Search for: ```[usb-wifi]```
* Append "source": ```type=driver|compile_rescue|source```

## Correct wifi driver version keys
* Edit the file: ```/snx_sdk/driver/usb-wifi/src/driver/Makefile```
* Modify the line to this: ```SUB_DIRS-$(CONFIG_MODULE_USB_WIFI_RTL8188EUS_4_3_0_3) += rtl8188EUS_v4.3.0.3_10997```
* Modify the line to this: ```SUB_DIRS-$(CONFIG_MODULE_USB_WIFI_RTL8188EUS_4_3_15) += rtl8188EUS_v4.3.15_13239_simpleconfig```

## Start Realtek SimpleConfig during boot
* Edit the file: ```snx_sdk/filesystem/rootfs/src/target/root/etc_default/init.d/rc.local```
* Add the following instruction at the end of the file:
```
if [ ! -f /etc/wpa_supplicant.conf ]; then
	cp /bin/rtw_simple_config /tmp
	cd /tmp
	./rtw_simple_config -i wlan0 -p 12345678 -n camera -c /etc/wpa_supplicant.conf &
	sleep 5s
fi
ifconfig wlan1 up
hostapd -B /etc/hostapd.conf
```

## Enable concurrent mode
* Edit the file: ```/snx_sdk/driver/usb-wifi/src/driver/rtl8188EUS_v4.3.15_13239_simpleconfig/Makefile```
* Search for: ```SONIX926```
* Uncomment the line: ```#EXTRA_CFLAGS += -DCONFIG_CONCURRENT_MODE```
* Edit the file: ```/snx_sdk/filesystem/rootfs/src/target/root/etc_default/init.d/rc.local```
* Create file hostapd.conf in: ```/snx_sdk/filesystem/rootfs/src/target/root/etc_default/```
With contents:
```
interface=wlan1
ctrl_interface=/var/run/hostapd
ssid=camera
channel=2
wpa=2
wpa_passphrase=password
auth_algs=1
ignore_broadcast_ssid=0
eap_server=1

driver=rtl871xdrv
beacon_int=100
hw_mode=g
ieee80211n=1
wme_enabled=1
ht_capab=[SHORT-GI-20][SHORT-GI-40]
wpa_key_mgmt=WPA-PSK
wpa_pairwise=CCMP
max_num_sta=8
wpa_group_rekey=86400
```

## Enable Sonix EZ-SETUP
* later on select "EZ-SETUP" in "make menuconfig".
* Edit the file: ```/snx_sdk/app/ez-setup/src/ez-setup/Makefile```
* Change: "CONFIG_MODULE_USB_WIFI_RTL8188EUS_4_3_0_3_10997" to "CONFIG_MODULE_USB_WIFI_RTL8188EUS_4_3_0_3"
* Add:
```
ifeq ($(CONFIG_MODULE_USB_WIFI_RTL8188EUS_4_3_15), y)
CFLAGS 		+= -DRTL8188=1
endif
```



## Compilation of the firmware
* navigate to: ```/snx_sdk/buildscripts/```
* execute: ```make sn98660_402mhz_sf_defconfig```
* execute: ```make menuconfig```
* modify size: Flash Layout > NVRAM Partition > NVRAM partition size: 16
* deselect both: Flash Layout > Kernel Partition  (don't put kernel in any FIRMWARE)
* Modify size: Flash Layout > Root File System > Root File System Partition Size: 300 (224 -> 300)
* Deselect: Flash Layout > Rescue System Partition
* Select both:  Flash Layout > Configure File partition > erase etc
* Select: User / Vendor Setting > wpa version 0.8
* Select: Sonix Driver > select optical sensor sc2135 (deselect others)
* Select: Sonix Driver > USB WiFi Drivers > RTL8188EUS v4.3.0.15 with simpleconffig
* Select: Sonix Driver > NVRAM support: enable
* Optional: Select: rtsp_server, ez-setup
* Execute: ```make```
* Execute: ```make install```
* Copy the file FIRMWARE_660R.bin from /snx_sdk/image/ and place it on a sdcard to flash to the camera.



# TODO:
* Fix and describe snx_rtsp_server usage
* Fix sonix_proj
* Describe how to install snx_rtsp_server
* Describe how to add Sonix_proj
* Describe how to setup the camera 
* Describe how to change the password
* Describe how to connect telnet
* Describe how to view the webui at: http://xx.xx.xx.xx:8000
* Enable Sonix EZ-SETUP ssid=UID.conf    ssid_key=w^2smpAz
   snx_rst


## Add snx_rtsp_server
(I've unable to compile the code thus )
Download the binary from samtap: https://github.com/samtap/fang-hacks/blob/0d2913f11b6bcf471f97e7bb29e6d4b5777c1dbf/usr/bin/snx_rtsp_server  
And place it here: "/home/dev/SN986_1.60_QR_Scan_019a_20160606_0951/snx_sdk/rootfs/bin/"  
set execution rights by: chmod +x snx_rtsp_server
chmod +x snx_rtsp_server

## How to connect to the camera
8 digits pincode: 12345678
For IOS download the app "USR SimpleConfig" from the AppStore.
Make sure you are connected on a 2.4Ghz network

Create online a QRCode with the pincode


