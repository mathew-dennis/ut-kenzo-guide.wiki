Welcome to the kenzo_ubuntu_touch wiki!

 Random stuff that i found helpfull
# install gcc -7 and g++ -7 
go to halium root folder 


source build/envsetup.sh && breakfast kenzo && export USE_HOST_LEX=yes
make clean
make halium-boot -j2
make systemimage -j2
https://pastebin.ubuntu.com/p/TpRyh5HNbB/


#unpack repack and flash boot image

./unpackbootimg -i halium-boot.img -o ha

./mkbootimg  --kernel  ha/halium-boot.img-zImage  --ramdisk  ha/halium-boot.img-ramdisk.gz --cmdline ha/halium-boot.img-cmdline --base ha/halium-boot.img-base  --header_version 0  --hashtype  sha256  -o halium

fastboot flash boot halium

fastboot reboot





./mer_verify_kernel_config  /media/appu/dataext4/l/halium/kernel/xiaomi/msm8956/arch/arm64/configs/lineageos_kenzo_defconfig 


./check-kernel-config  /media/appu/ext_drv2/halium_salfish/kernel/xiaomi/msm8956/arch/arm64/configs/lineageos_kenzo_defconfig -w

./halium-install -p ut /media/appu/ext_drv2/stuff/ubuntu-touch-hybris-xenial-edge-arm64-rootfs.tar.gz /media/appu/ext_drv2/stuff/16/system.img

./halium-install -p ut /media/appu/ext_drv2/stuff/ubuntu-touch-hybris-xenial-edge-arm64-rootfs.tar.gz /media/appu/ext_drv2/stuff/16/system.img

#on first boot----------------------------------------------------

sudo -i # And enter your password
sudo mount -o remount,rw /
cat /var/lib/lxc/android/rootfs/ueventd*.rc|grep ^/dev|sed -e 's/^\/dev\///'|awk '{printf "ACTION==\"add\", KERNEL==\"%s\", OWNER=\"%s\", GROUP=\"%s\", MODE=\"%s\"\n",$1,$3,$4,$2}' | sed -e 's/\r//' >/usr/lib/lxc-android-config/70-kenzo.rules






ssh phablet@10.15.19.82 

sudo -i

cp /system/etc/wifi/WCNSS_qcom_cfg.ini /data/misc/wifi/WCNSS_qcom_cfg.ini

sudo echo 1 > /dev/wcnss_wlan

sudo echo sta > /sys/module/wlan/parameters/fwpath






sudo touch /var/log/syslog
sudo chown syslog:syslog /var/log/syslog
sudo initctl stop rsyslog
sudo initctl start rsyslog

reboot

#----------------------------------------------------------------

mkbootimg
       --kernel <halium-boot.img-zImage>
       [ --ramdisk ha/halium-boot.img-ramdisk.gz> ]
       [ --second <halium-boot.img-second_offset> ]
       [ --dtb <filename> ]
       [ --recovery_dtbo <filename> ]
       [ --recovery_acpio <filename> ]
       [ --cmdline <halium-boot.img-cmdline> ]
       [ --board <halium-boot.img-board> ]
       [ --base <halium-boot.img-base> ]
       [ --pagesize <pagesize> ]
       [ --dt <filename> ]
       [ --kernel_offset <base offset> ]
       [ --ramdisk_offset <base offset> ]
       [ --second_offset <base offset> ]
       [ --tags_offset <base offset> ]
       [ --dtb_offset <base offset> ]
       [ --os_version <A.B.C version> ]
       [ --os_patch_level <YYYY-MM-DD date> ]
       [ --header_version <0> ]
       [ --hashtype <sha1(default)|sha256> ]
       [ --id ]
       -o|--output <filename>
       
       mkbootimg  --kernel  ha/halium-boot.img-zImage  --ramdisk  ha/halium-boot.img-ramdisk.gz  -o lamiiiii
       
       mkbootimg  --kernel  ha/boot.img-zImage  --ramdisk  ha/boot.img-ramdisk.gz  -o lamiiiii

https://pastebin.ubuntu.com/p/Pphtcqc96M/ dmesg






./halium-install -p ut /media/appu/ext_drv2/stuff/ubports-touch.rootfs-xenial-armhf.tar.gz /media/appu/ext_drv2/stuff/16/system.img

./halium-install -p ut /media/appu/ext_drv2/stuff/ubuntu-touch-hybris-xenial-edge-arm64-rootfs.tar.gz /media/appu/ext_drv2/stuff/16/system.img


./check-kernel-config  /media/appu/dataext4/halium9/kernel/xiaomi/msm8956/arch/arm64/configs/lineageos_kenzo_defconfig 


#make a kernal

#link to tool chain below
#export CROSS_COMPILE=/media/appu/dataext4/l/halium/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin/aarch64-linux-android-

export CROSS_COMPILE=/media/appu/ext_drv2/AGNi_pureMIUI-AGNi_kenzo/uber/aarch64-linux-android-8.x/bin/aarch64-linux-android-

export LD_LIBRARY_PATH=/media/appu/ext_drv2/AGNi_pureMIUI-AGNi_kenzo/uber/lib/
make clean && make mrproper

export ARCH=arm64
export SUBARCH=arm64
make agni_kenzo-pie_defconfig 
#make menuconfig
make -j2

sudo mount -o remount,rw /
DEVICE=kenzo # replace with your device codename
cat /var/lib/lxc/android/rootfs/ueventd*.rc /vendor/ueventd*.rc | grep ^/dev | sed -e 's/^\/dev\///' | awk '{printf "ACTION==\"add\", KERNEL==\"%s\", OWNER=\"%s\", GROUP=\"%s\", MODE=\"%s\"\n",$1,$3,$4,$2}' | sed -e 's/\r//' >/etc/udev/rules.d/70-$DEVICE.rules



sudo route add default gw  10.15.19.100 192.168.43.121 2402:3a80:12a0:3612:5d68:e6d3:471e:8c8e 2402:3a80:12a0:3612:ae7b:69f0:877e:68db 

echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf

resolvconf -u

sudo mount -o remount,rw /

sudo apt install pulseaudio-modules-droid-24
CONFIG_MODULES=y
# CONFIG_MODULE_FORCE_LOAD is not set
CONFIG_MODULE_UNLOAD=y
CONFIG_MODULE_FORCE_UNLOAD=y
CONFIG_MODVERSIONS=y
# CONFIG_MODULE_SRCVERSION_ALL is not set
# CONFIG_MODULE_SIG is not set


sudo nano /var/lib/lxc/android/config

dmesg -w > log
scp phablet@10.15.19.82:/home/phablet/log ./log
is there a way to import salfish os device configuration to ubuntu touch



 ssh-keygen -f "/home/appu/.ssh/known_hosts" -R "10.15.19.82"


adb

adb shell

mkdir /b

mount /data/system.img /b

chmod +x /b/halium/etc/rc.local

umount /b

sync

reboot




insmod /home/phablet/Documents/wlan.ko


for halium 7


strace test_audio
pulseaudio -n -vvv -F /etc/pulse/touch.pa








 sudo -i

 service ofono stop

OFONO_RIL_DEVICE=ril OFONO_RIL_RAT_LTE=1 OFONO_RIL_TRACE=y OFONO_RIL_NUM_SIM_SLOTS=2 ofonod -n -P provision,udev*,dun*,smart*,hfp_bluez5,stktest,sap



sudo -i
unset LD_LIBRARY_PATH && unset LD_PRELOAD
/system/bin/logcat


to add to init.qcom.rc

service init_wlan_bt /system/bin/sh /system/etc/init_wlan_bt.sh
    class main
    user root
    group root
    oneshot
    



for halium 9


source build/envsetup.sh && breakfast kenzo

make clean && make halium-boot -j2 && make systemimage  && mka vendorimage

mkdir /a

mount /data/android-rootfs.img /a

mkdir firmware metadata persist dsp

cd /

umount /a

sync

mkdir /b

mount /data/rootfs.img /b

nano /b/var/lib/lxc/android/config

cd /

umount /b
sync




flex
sudo apt-get install -y flex-old




disables the fllowing in l/halium liniage.mk
# Inherit some common CM stuff.
git hub


git push kenzo HEAD:Halium-7


move to new branch

git branch -m Halium-7 Halium-7.1
git fetch origin
git branch -u origin/Halium-7.1 Halium-7.1
git remote set-head origin -a