```
CONFIG_KALLSYMS=y
CONFIG_KGDB=y
CONFIG_DEBUG_INFO=y
CONFIG_FRAME_POINTER=y
ARCH_OPTIONAL_KERNEL_RWX=y
# CONFIG_STRICT_KERNEL_RWX is not set
# CONFIG_DEBUG_INFO_REDUCED is not set
CONFIG_KGDB_SERIAL_CONSOLE=y
CONFIG_KGDB_KDB=y
CONFIG_MAGIC_SYSRQ=y


LIB80211_DEBUG=y
ATH11K_DEBUG=y
```

```
scripts/config --enable CONFIG_KGDB \
               --enable CONFIG_KGDB_KDB \
               --enable CONFIG_KGDBOC_ETH \
               --disable CONFIG_KGDB_SERIAL_CONSOLE \
               --enable CONFIG_MAGIC_SYSRQ \
               --enable CONFIG_DEBUG_INFO \
               --enable CONFIG_FRAME_POINTER
```

In theory all is avaliable

## Debug last boot
```
last -x | grep reboot
journalctl -k -b -1
journalctl -b -1
sudo apt install linux-crashdump
```
```
sudo insmod kgdboe.ko kallsyms_lookup_name_address=0x$(sudo cat /proc/kallsyms | grep 'T kallsyms_lookup_name' | awk '{print $1}') device_name=eth0 kgdbwait=1

```
```
set architecture aarch64
```
```
target remote udp:192.168.40.225:31337
```