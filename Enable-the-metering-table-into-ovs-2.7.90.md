
Adding a OF-1.3 meter
```
pou@ubuntu:~$ sudo ovs-ofctl -O OpenFlow13 add-meter br0 meter=1,kbps,band=type=drop,rate=10
OFPT_ERROR (OF1.3) (xid=0x2): OFPMMFC_INVALID_METER
OFPT_METER_MOD (OF1.3) (xid=0x2): ADD meter=1 kbps bands=
type=drop rate=10
```


```
pou@ubuntu:~$ sudo ovs-vsctl list bridge edge
[sudo] password for pou: 
_uuid               : b32534a9-cca1-4c8e-8407-772b6bc8bebe
auto_attach         : []
controller          : [8f845495-9556-4122-8629-4c558662df91]
datapath_id         : "0000e0d55ec02d05"
datapath_type       : ""
datapath_version    : "2.7.90"
external_ids        : {}
fail_mode           : []
flood_vlans         : []
flow_tables         : {}
ipfix               : []
mcast_snooping_enable: false
mirrors             : []
name                : edge
netflow             : []
other_config        : {}
ports               : [495fb65b-9be3-4d1a-b169-68ef603c76f4, 63f654e6-0f4a-4f1b-8bf0-08b5619c5a19, a2af8c4f-006a-40e2-aae1-5ea7f14b62c8]
protocols           : ["OpenFlow13"]
rstp_enable         : false
rstp_status         : {}
sflow               : []
status              : {}
stp_enable          : false

```
# References:

[1] https://www.mail-archive.com/ovs-discuss@openvswitch.org/msg05043.html

[2]