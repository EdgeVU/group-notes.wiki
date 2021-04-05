[[infiniband-setup]]

### Get access to DAS first 
see https://animeshtrivedi.github.io/das-readme 

### SSH to the nodes
If your public ssh key is shared: ssh username@al01.anac.cs.vu.nl

### Check IP conf on the nodes
ipmitool -H 192.168.1.201 -U username -P password sel

### Using it on Firefox
1. Create ssh tunnel: ssh -D 1080 -q -N username@al01.anac.cs.vu.nl
2. Firefox -> Preferences -> Connection settings -> Socks host: localhost, port 1080, SOCKS_v5
3. Browse to 192.168.1.201
4. Login
    * username: username
    * password: password

### To make NAT work
This is not persistent

sudo iptables -t nat -I POSTROUTING --out-interface eno2 -j MASQUERADE

### Apply network update settings
in /etc/netplan

1. sudo netplan apply
2. sudo systemctl restart systemd=network

### NFS server settings
1. /srv/nfstest (rw,sync,all_squash,anonuid=1026,anongid=1026)
2. chown -R nobody:nogroup /srv/nfstest/

### Boot sequence
* Boot mode select: DUAL
* Legacy to EFI support: Disabled

* Boot option #1: UEFI USB Key
* Boot option #2: USB Hard Disk: Samsung Flash Drive FIT 1100

* Boot option #3: UEFI Network
* Boot option #4: UEFI Hard DIsk 
* Boot option #5: Hard Disk: Intel SSDSC2KB400GB

* Boot option #6: USB Floppy
* Boot option #7: USB Lan
* Boot option #8: CD/DVD
* Boot option #9: Network: IBA GE Slot 1800 v1584

* Boot option #10: UEFI CD/DVD
* Boot option #11: USB CD/DVD
* Boot option #12: UEFI USB CD/DVD:UEFI:Samsung Flaash Drive FIT 1100