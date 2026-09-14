Welcome to the wiki for my Packet Tracer practice lab! I'm using this lab to practice networking concepts. You can find a record of my work in the [[Journal]].
## 14/09/2026

I will create a Packet Tracer lab that starts with a office made up of a few departments. These departments will be on separate subnets and VLANs coordinated by a central router.

I decided to use two 2911 routers, one to act as an edge router for WAN access, and one to act as the internal router for the network. I connected 3 x 2960 switches, each acting as a different “floor” of the building. Each switch initially has three PCs connected to it to represent end users.
  

![image.png](https://codahosted.io/docs/9aINd0Mg0K/blobs/bl-0lWaP4YXQs/25883573fba52eb1fb24eb4cacceda35df99d2038d8ba5cff4f842ff988325e02dd3667149a9fb8689068d76346863304e0ee63f551743ec0ef2cac0246a7e50975df375a25781b4c1024b489f80fe57fcc0edc68bbe9b16e8dbb54ae6827bd613c75348)

## Router configuration

Hostname
Console line password
Vty line password
Banner message (`banner motd #Welcome to Josh's lab. Unauthorised access to network devices is strictly prohibited.#`)
`ip domain name nebula.local`
Generate crypto keys and enable SSH on vty lines.
Turn off DNS lookup (`no ip domain-lookup`)
`enable secret scully`
`service password-encryption`
## Switch configuration

Hostname
SVI interface (vlan 99)
Enable secret & password encryption
Console and vty line configuration and ssh
## VLANs

Created subinterfaces on router01

![image.png](https://codahosted.io/docs/9aINd0Mg0K/blobs/bl-KfHNSSBTf0/558d2a0bf585e673936918551adf8ab1ca283a676b321d82057b5c8e1f2a5fe6ad66a31f1c499ff457691265474dcf37afb5d3503d8668085f95ff116229c872dd583e24f378b7e798fd34ce40735cf5645e7021956b8dff733b1aa54e7351357d72af72)

Trunking between switches

Assigning VLANs to access interfaces on each switch

Assign addresses to end devices  

## Verification

Verifying connection from end devices to default gateway
Verifying connection between end devices on same VLANs
Verifying connection between end devices on different VLANs
Verifying able to ssh from router to each switch