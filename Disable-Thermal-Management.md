[Some] thermal management programs (e.g., mi_thermald) tend to interfere with charging control tweaks.

ACC pauses mi_thermald dynamically.

If that's not enough, the following script creates and installs a Magisk/KernelSU module that disables all userspace thermal management programs, except those whose names contain the string "qti".

If a bootloop occurs, the module disables itself.
Still, use at your own risk.
Paste and run on terminal (as root) to install. Reboot afterwards.
```
(dir=/data/adb/modules_update/vr25.fry/system
rm -rf ${dir%/*} 2>/dev/null
mkdir -p $dir

for i in $(pgrep -fl thermal | cut -d ' ' -f 2 | grep -v qti); do
  j=$i
  i=$dir${i#/system}
  mkdir -p ${i%/*}
  touch $i
  magisk --clone-attr $j $i
done

echo '#!/system/bin/sh
(touch ${0%/*}/disable
while [ .$(getprop sys.boot_completed) != .1 ] && [ ! -d /sdcard/Android ]; do
  sleep 5
done
sleep 60
rm ${0%/*}/disable $0
exit &) &' > ${dir%/*}/post-fs-data.sh)
```