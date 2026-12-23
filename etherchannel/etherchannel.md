# Configuration EtherChannel

## Konfigurasi Switch 1

```
en
conf t
hostname SW1
vlan 10
name GAMING
ex

inter f0/3
switchport mode access
switchport access vlan 10
ex
end
```

## Konfigurasi Switch 2

```
en
conf t
hostname SW2
vlan 10
name GAMING
ex

inter f0/3
switchport mode access
switchport access vlan 10
ex
end
```

## Switch 1

```
conf t
inter ra f0/1-2
switchport mode trunk
ex
end
```

## Switch 2

```
conf t
inter ra f0/1-2
switchport mode trunk
ex
end
```

## Switch 1

```
conf t
inter ra f0/1-2
channel-group 1 mode active
ex
end

conf t
inter port-channel 1
switchport mode trunk
ex
end
```

## Switch 2

```
conf t
inter ra f0/1-2
channel-group 1 mode active
ex

inter port-channel 1
switchport mode trunk
ex
end
```

## Check

Switch 1 dan 2

```
show etherchannel summary
show spanning-tree vlan 10
```

## Save

```
copy running-config startup-config
```

