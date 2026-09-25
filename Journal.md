This is the journal page for my practice lab. I will record my work here.
## 14/09/2026

I will create a Packet Tracer lab that starts with a office made up of a few departments. These departments will be on separate subnets and VLANs coordinated by a central router.

I decided to use two 2911 routers, one to act as an edge router for WAN access, and one to act as the internal router for the network. I connected 3 x 2960 switches, each acting as a different “floor” of the building. Each switch initially has three PCs connected to it to represent end users.
### Router configuration

On each router:
- Configured the host name
- Secured Console and VTY lines 
- Configured banner message (`banner motd #Welcome to Josh's lab. Unauthorised access to network devices is strictly prohibited.#`)
- Configured domain name: `ip domain name nebula.local`
- Generate crypto keys and enabled SSH on vty lines.
- Turned off DNS lookup (`no ip domain-lookup`)
- Created Enable secret & enabled password encryption.
### Switch configuration
For each switch:
- Configured the hostname
- Configured banner message (`banner motd #Welcome to Josh's lab. Unauthorised access to network devices is strictly prohibited.#`)
- Created an SVI interface (VLAN 99)
- Created Enable secret & enabled password encryption.
- Secured Console and VTY lines.
- Configured SSH
### VLANs

- Created sub-interfaces on Router01
- Enabled trunking between switches
- Assigning VLANs to access interfaces on each switch
- Assigned addresses to end devices  
### Verification

Verified connection from end devices to default gateway
Verified connection between end devices on same VLANs
Verified connection between end devices on different VLANs
Verified able to SSH from router to each switch

## 25/09/2026

- Created EtherChannel links between each Switch
- Due to limitations of Packet Tracer, routers cannot have sub-interfaces on port-channels. To allow set up of EtherChannel between Switch01 and the router, the router was changed to an L3 switch, now known as L3Switch01. This device was configured using the steps shown under "Router Configuration" on 14/09/26.
- Set the native VLAN on all trunks to 99. Removed VLAN 1 from allowed VLANs on all trunks.
- Verified hosts on different VLANs can still ping each other.
- Configured OSPF on L3Switch01 and EdgeRouter (process 10, area 10). These now share routes for the internal networks.