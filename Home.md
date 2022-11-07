# Welcome to the elimos wiki!

# Making full use of the filesystem
The root filesystem size is minimal, to minimise production time in manufacturing.

The image contains both `parted` and the ext fs tools, so the root fs can be expanded. Also, any custom partition scheme can be implemented (e.g. a separate data partition?)

## Expanding the root filesystem

```
# parted /dev/mmcblk0 -- resizepart 2 100%
Information: You may need to update /etc/fstab.

# resize2fs /dev/mmcblk0p2
resize2fs 1.45.6 (20-Mar-2020)
Filesystem at /dev/mmcblk0p2 is mounted on /; on-line resizing r[ 1277.631446] EXT4-fs (mmcblk0p2): resizing filesystem from 131072 to 1938304 blocks
equired
old_desc_blocks = 1, new_desc_blocks = 1
[ 1279.546832] EXT4-fs (mmcblk0p2): resized filesystem to 1938304
The filesystem on /dev/mmcblk0p2 is now 1938304 (4k) blocks long.

# df -h
Filesystem                Size      Used Available Use% Mounted on
/dev/root                 7.3G    319.6M      6.6G   4% /
devtmpfs                 48.8M         0     48.8M   0% /dev
tmpfs                    57.3M         0     57.3M   0% /dev/shm
tmpfs                    57.3M     36.0K     57.3M   0% /tmp
tmpfs                    57.3M     28.0K     57.3M   0% /run

```

# Wifi config

## STA mode

### Automatic config

The easy way to configure STA mode for WPA2 and DHCP is to call `wifi-start.sh` with the desired SSID and password.
However, you can read the following paragraphs for a manual method that gives you more control.

### Manually setting credentials 


```
# wpa_passphrase "TestSSID" "TestPassword" > /etc/wpa_supplicant.conf
# cat /etc/wpa_supplicant.conf
network={
        ssid="TestSSID"
        #psk="TestPassword"
        psk=91dca48bbad1d0d9d205e24d61a6169a3cac3f248e1361c176a11eed8c2fbde0
}
```

### Manually starting WPA supplicant
```
# wpa_supplicant -B -D nl80211 -i wlan0 -c /etc/wpa_supplicant.conf
Successfully initialized wpa_supplicant
rfkill: Cannot open RFKILL control device
rfkill: Cannot get wiphy information
```

### Manually assigning network parameters via DHCP
```
# dhcpcd -iwlan0
sending commands to dhcpcd process
# ifconfig
eth0      Link encap:Ethernet  HWaddr AA:90:6E:64:27:CD
          UP BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
          Interrupt:46

lo        Link encap:Local Loopback
          inet addr:127.0.0.1  Mask:255.0.0.0
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

wlan0     Link encap:Ethernet  HWaddr 18:93:7F:03:A5:E3
          inet addr:192.168.1.91  Bcast:192.168.1.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:18 errors:0 dropped:0 overruns:0 frame:0
          TX packets:25 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:2686 (2.6 KiB)  TX bytes:3778 (3.6 KiB)
```
