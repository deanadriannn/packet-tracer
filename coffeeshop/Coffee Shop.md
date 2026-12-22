# Cisco Packet Tracer Coffee Shop

## Manage Switch

```
en
conf t
hostname CoffeeShop-SW
no ip domain-lookup
enable secret Cisco123!
service password-encryption
banner motd #
[Enter]
Unauthorized access is prohibited!
[Enter]
#
line console 0
password Cisco123!
login
logging synchronous
end
```


VLAN 10

```
conf t
vlan 10
name MANAGEMENT_OFFICE
ex
```


VLAN 20

```
vlan 20
name POS
ex
```


VLAN 30

```
vlan 30
name GUEST_WIFI
ex
```


VLAN 99

```
vlan 99
name NETWORK_MANAGEMENT
ex
```


Assigning switchport

```
inter ra f0/1-5
description MANAGEMENT_OFFICE_DEVICES
switchport mode access
switchport access vlan 10
spanning-tree portfast
ex
```


```
inter ra f0/6-10
description POS_DEVICES
switchport mode access
switchport access vlan 20
spanning-tree portfast
ex
```


```
inter f0/11
description GUEST_WIRELESS_ACCESS_POINT
switchport mode access
switchport access vlan 30
spanning-tree portfast
ex
```


trunk

```
inter g0/1
description TO_COFFEESHOP_RTR
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,20,30,99
no shut
ex
```

switch IP to manage through ssh

```
interface vlan 99
description SWITCH_MANAGEMENT
ip address 192.168.99.2 255.255.255.0
no shut
ex
```


gateway

```
ip default-gateway 192.168.99.1
```


ssh

```
ip domain-name ittechstudies.local
username admin privilege 15 secret Cisco123!
crypto key generate rsa
[Enter]
1024
ip ssh version 2
line vty 0 15
login
login local
transport input ssh
exec-timeout 10
end
```


check

```
show vlan brief
show ip inter brief
show running-config
```


## Configure Router

Router setup and sub interfaces

```
en
conf t
hostname CoffeeShop-RTR
no ip domain-lookup
enable secret Cisco123!
service password-encryption
banner motd #
[Enter]
Unauthorize access is prohibited!
[Enter]
#
line console 0
password Cisco123!
login
logging synchronous
end
```


connect to ISP

```
conf t
inter g0/0
description TO_ISP
no shut
ex
```


connect to switch

```
inter g0/1
description TO_COFFEESHOP_SW
no shut
ex
```


sub interfaces vlan 10

```
inter g0/1.10
description MANAGEMENT_OFFICE_GATEWAY
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
ex
```


sub interfaces vlan 20

```
inter g0/1.20
description POS_GATEWAY
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
ex
```


sub interfaces vlan 30

```
inter g0/1.30
description GUEST_WIFI_GATEWAY
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
ex
```

sub interfaces vlan 99

```
inter g0/1.99
description NETWORK_MANAGEMENT_GATEWAY
encapsulation dot1Q 99
ip address 192.168.99.1 255.255.255.0
ex
end
```


check

```
show ip inter brief
```


DHCP exclude

```
conf t
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp excluded-address 192.168.30.1 192.168.30.20
```

OFFICE DHCP

```
ip dhcp pool MANAGEMENT_OFFICE
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 8.8.8.8
ex
```

POS DHCP

```
ip dhcp pool POS
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
dns-server 8.8.8.8
ex
```

GUEST WIFI DHCP

```
ip dhcp pool GUEST_WIFI
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
dns-server 8.8.8.8
ex
```


check 

```
show ip dhcp pool
```


## Access Control List (ACL)

Masih di router

```
en
conf t
ip access-list extended GUEST_RESTRICTIONS
permit udp any eq bootpc any eq bootps
deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
deny ip 192.168.30.0 0.0.0.255 192.168.99.0 0.0.0.255
permit ip 192.168.30.0 0.0.0.255 any
ex
```


apply ACL

```
inter g0/1.30
ip access-group GUEST_RESTRICTIONS in
ex
```


save configuration (router dan switch)

```
copy running-config startup-config
```