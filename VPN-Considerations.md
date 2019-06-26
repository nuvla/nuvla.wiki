
## Motivation

### Primary Purpose

The primary purpose for integrated VPN support into the Nuvla ecosystem is to **simplify the network configuration** to facilitate access to services running on the edge. Without a VPN, access to edge services is challenging because in many deployment scenarios the edge device "owner" cannot modify the local network configuration. 

Almost all networks now allow outbound (with return) connections on a limited number of well known ports. These can be reused for the VPN to allow the edge device to be seen with no or minimal changes to the local network. 

A simplified network configuration requires:

 - A single port to be open (with return) on the edge network.
 - The 
 

 - What are the primary purposes of the VPN?

### Secondary Purpose

 - What are the secondary purposes of the VPN?

## Entities

 - What entities (human and machine) will have access to VPN(s)?
 - How are the VPNs segmented? Who grants access?
 - How are the entities grouped?
 - Will any entities have access to more than one VPN? 
 - Interactions between the VPN and other services? 

## Credential Management

 - What types of credentials are used?
 - Who manages the VPN credentials? Who's responsible for them?
 - Where are private/sensitive credentials generated?
 - Where are private/sensitive credentials stored? How (clear, encrypted, etc.)?
 - How are private/sensitive credentials transmitted to clients? 

## Address Management

 - How are addresses for VPNs handled?
 - Any need or benefit in using IPv6? IPv4?
 - What traffic passes through/around the VPN?

## Configuration Management

 - Who manages the VPN configuration? Who's responsible for it? 
 - Where is the "truth" of the VPN configuration stored?

## Implementations/Technologies

 - Resource requirements for the technology?  Can run on Raspberry Pi?
 - What are the requirements for performance? 
 - Does the technology need to run on "bare" metal or can it be fully containerized?
 - Does the technology support both IPv4 and IPv6?

### IPsec (Swan)

[IPsec](https://en.wikipedia.org/wiki/IPsec) provides a suite of protocols for securing communications at the IP Packet layer. There are many VPN implementations based on the IPsec protocols. One such implementation is [strongSwan](https://www.strongswan.org/).

### OpenVPN

[OpenVPN](https://openvpn.net/) is probably the most well known Open Source VPN implementation.

### WireGuard

[WireGuard](https://www.wireguard.com/) is a new VPN implementation that aims to be fast, lightweight, and secure. 

## Follow Up

After the discussion someone will have to draw sequence diagram with all stakeholders human/machine, actions, where data are stored, which data are shared and the team will agree later on it before starting the implementation.

This will help to: not forget something, to imagine what need to be taken into account when we generate access for human, adding NuvlaBox to an organization, and the impact on the configuration on every nodes.

