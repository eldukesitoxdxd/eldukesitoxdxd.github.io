---
title: "Inter-VLAN Routing with Router-on-a-Stick"
description: "Configuring VLANs, trunks and router-on-a-stick in Cisco Packet Tracer"
date: 2026-12-17T18:00:00-05:00
draft: false
license: false
image: banner.png
categories:
    - Networking
tags:
    - cisco
    - vlan
    - packet tracer
---

## Scenario

![Scenario](cisco1.png)

## Configure VLANs (10, 20, 30)

```
Switch>enable
Switch#conf t
Switch(config)#hostname SW1
SW1(config)#
```

```text
SW1(config)#vlan 10
SW1(config-vlan)#vlan 20
SW1(config-vlan)#vlan 30
SW1(config-vlan)#exit
SW1(config)#end
SW1#
```

> [!TIP]
> Do the same on SW2 and SW3.

```text
SW1#show vlan brief
```

{{< figure src="cisco2.png" alt="show vlan brief" width="700" >}}

### Assign ports to the VLANs

```text
SW1#conf t
SW1(config)#interface f0/1
SW1(config-if)#switchport mode access
SW1(config-if)#switchport access vlan 10

SW1(config)#interface f0/5
SW1(config-if)#switchport mode access
SW1(config-if)#switchport access vlan 20

SW1(config)#interface f0/10
SW1(config-if)#switchport mode access
SW1(config-if)#switchport access vlan 30

SW1(config-if)#exit
SW1(config)#end
SW1#
```

```text
SW1#show vlan brief
```

{{< figure src="cisco3.png" alt="Ports assigned to the VLANs" width="700" >}}

> [!TIP]
> Do the same on SW3.

## Configure the management VLAN

```text
SW1#conf t
SW1(config)#vlan 99
SW1(config-vlan)#name management
SW1(config-vlan)#end
SW1#
```

```text
SW1#conf t
SW1(config)#interface vlan 99
SW1(config-if)#ip address 172.16.99.11 255.255.255.0
SW1(config-if)#no shutdown
SW1(config-if)#end
SW1#
```

{{< figure src="cisco4.png" alt="VLAN 99 interface" width="700" >}}

> [!TIP]
> Do the same on SW2 and SW3, each with its own IP: SW2 → `172.16.99.12` and SW3 → `172.16.99.13`.

## Configure the trunk link

```text
SW1#conf t
SW1(config)#interface g0/1
SW1(config-if)#switchport mode trunk
SW1(config-if)#switchport trunk native vlan 99
SW1(config-if)#end
SW1#
```

```text
SW1#show interface trunk
```

{{< figure src="cisco5.png" alt="show interface trunk on SW1" width="700" >}}

On SW2:

{{< figure src="cisco6.png" alt="Trunk on SW2 before configuring it" width="700" >}}

```text
SW2#conf t
SW2(config)#interface g0/1
SW2(config-if)#switchport mode trunk
SW2(config-if)#switchport trunk native vlan 99
SW2(config-if)#end
SW2#
```

```text
SW2#show interface trunk
```

{{< figure src="cisco7.png" alt="show interface trunk on SW2" width="700" >}}

> [!TIP]
> Do the same on the link between SW2 and SW3.

## Configure inter-VLAN routing

First, the SW2 port that connects to the router must also be a trunk:

```text
SW2#conf t
SW2(config)#interface f0/24
SW2(config-if)#switchport mode trunk
SW2(config-if)#switchport trunk native vlan 99
SW2(config-if)#end
SW2#
```

{{< figure src="cisco8.png" alt="Trunk to the router" width="700" >}}

> [!NOTE]
> The port must be up.

Then, create one subinterface per VLAN on the router:

```text
Router#conf t
Router(config)#hostname R1
R1(config)#end
R1#

R1#conf t
R1(config)#interface g0/0.10
R1(config-subif)#encapsulation dot1q 10
R1(config-subif)#ip address 172.16.10.1 255.255.255.0
R1(config-subif)#exit

R1(config)#interface g0/0.20
R1(config-subif)#encapsulation dot1q 20
R1(config-subif)#ip address 172.16.20.1 255.255.255.0
R1(config-subif)#exit

R1(config)#interface g0/0.30
R1(config-subif)#encapsulation dot1q 30
R1(config-subif)#ip address 172.16.30.1 255.255.255.0
R1(config-subif)#exit

R1(config)#interface g0/0.99
R1(config-subif)#encapsulation dot1q 99 native
R1(config-subif)#ip address 172.16.99.1 255.255.255.0
R1(config-subif)#exit
```

> [!WARNING]
> The IP `172.16.99.1` on subinterface g0/0.99 is the **default gateway** for every device in VLAN 99, so no switch can use that same IP. That is why the switches use `.11`, `.12` and `.13`.

Finally, bring up the physical interface:

```text
R1(config)#interface g0/0
R1(config-if)#no shutdown
```

Verify:

{{< figure src="cisco9.png" alt="Verification on R1" width="700" >}}

{{< figure src="cisco10.png" alt="Connectivity check" width="700" >}}

## Configure the default gateway

```text
SWX>enable
SWX#conf t
SWX(config)#ip default-gateway 172.16.99.1
```

> [!TIP]
> Do the same on SW1, SW2 and SW3.

{{< figure src="end.gif" alt="Demo" width="300" >}}