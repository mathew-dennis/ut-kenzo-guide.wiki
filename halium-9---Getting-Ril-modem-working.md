Usually Ril should work out of the box and may not require any fixes.if its not the following checks will help you find and hopefully fix the problem

First we need to update **/etc/ofono/ril_suplicant.conf** with is [this fix ](https://github.com/mathew-dennis/device_kenzo_halium9/blob/main/kenzo/ubuntu/ril_subscription.conf) and do a reboot and checkfor any change.

## firmware 
 first thing to check is if **modem firmware** is mounted **at /firmware** for this go to /firmware 

`cd /firmware`


if you can see some folders named images in  **/firmware** you are good here and can move to next checklist.
## logcat 
check logcat to see if there is any output


## Ril Deamon
we need to see if ril deamon is running for this we can strace it  
if its not exiting instantly you are good here too and can move to next step.


if it is exiting something is going wrong check if there is any libs missing and add them and do strace again until it does not exit out.

## logcat again
now we can check  Check logcat again to see if sim card is detected by ril deamon.
