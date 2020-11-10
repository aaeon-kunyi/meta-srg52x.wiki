Welcome to the meta-srg52x wiki!
===

### check soc type
---
$cat /sys/devices/soc0/family
##### AM33xx
$cat /sys/devices/soc0/machine
##### AM335X
---
### check kernel release version
$uname -r
##### 4.19.94-SRG52x-rt52
---

### WWAN/LTE modem connection with Network/Modem Manager
---
* $mmcli -m 0   # for check modem status
* $nmcli dev    # for list network interface devices
* $mmcli -m 0 -e # for enable EC25
* $nmcli con up id Modem # let modem to dialup and connection
* $ifconfig wwan0 # for check modem connection
---

