# OSPF Routing Home Lab

## Objective

Configure OSPF routing between two routers and verify connectivity between networks.

## Tools Used

* Cisco Packet Tracer

## Topology

Two routers (NY and LA) are connected.
Each router connects to a switch and a PC.
See the added files for the picture 

## Network Design

NY Router → Switch → PC1
LA Router → Switch → PC2

Routers exchange routing information using OSPF.

## Configuration Steps

1. Configure IP addresses on router interfaces.
2. Enable OSPF routing.
3. Advertise connected networks in area 0.
4. Verify neighbor relationships and routing tables.

## Commands Used

router ospf 1
network 192.168.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0

## Verification

See added files 

## Result

Routers successfully formed an OSPF neighbor relationship and exchanged routes, allowing communication between both networks.


Routers successfully formed an OSPF neighbor relationship and exchanged routes allowing communication between both networks.
