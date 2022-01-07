first thing to check is the mount log for errors 

/var/log/upstart/mount-android.log

most errors would show up here. for this case  /dsp was missing (for some reason mount script tries to mount it here instead of /android/dsp)
so,
mkdir /dsp

now check if there are files in there 

ls /dsp
 
now we need to create an entry in /var/lib/lxc/android/config to let lxc to mount dsp in to the container.
for that we add the following entry ,

lxc.mount.entry = /dsp dsp bind bind,optional 0 0

now we need to check from the container by entering in to the android shell ,  

LD_PRELOAD= LD_LIBRARY_PATH= lxc-attach -n android -e -- /bin/sh

ls /dsp
now the mount point will be populated with lot of files
