for halium 9 we need the system partition to be build as  system-as-root . (for treble devices it should already be there ). please check your boardconfig.mk for the following line if its there you can skip this step.

BOARD_BUILD_SYSTEM_ROOT_IMAGE := true

if the above is not there, we have add it,

as this change makes the android root read only , we may have to ship mount points for some important partitions like firmware,persist with the system image, for this we can use the line 

BOARD_ROOT_EXTRA_FOLDERS := \
    /firmware \
    /dsp \
    /persist 

nb: for now this is enough,but you may need to add more mount points depending on ur device .after successful boot do ls -ls / and add folders corresponding to broken symlinks.

These changes may bring in some context errors refer this commit to fix 
https://github.com/gigabyte-1000/android_device_xiaomi_kenzo/commit/3e8ea1e3194c19aa52b0b2618df249d4b1076dca#diff-30b9d15aecb84fc004f83370d35234b955cff4d0640892fe60e3c4a422ae3e3d