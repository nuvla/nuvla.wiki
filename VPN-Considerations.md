
## Motivation

### Primary Purpose

The primary purpose for integrated VPN support into the Nuvla ecosystem is to **simplify the network configuration** to facilitate access to services running on the edge.

Without a VPN, access to edge services is challenging because in most deployment scenarios the edge device "owner" cannot make any (significant) changes to the local network configuration. 

Almost all networks now allow outbound (with return) connections on a limited number of well known ports. These can be reused for the VPN to allow the edge device to be seen with no or minimal changes to the local network. 

A simplified network configuration requires:

 - A single port to be open (with return) on the edge network.
 - The ability to add clients (human, machines, and services) dynamically to the VPN configuration.

There must also be mechanisms for automated management of credentials and address allocation.
 
### Secondary Purpose

Although all native communication between services is encrypted and secured via SSL (usually over HTTPS), the VPN could also provide an additional layer of security in the ecosystem.

## Entities

 - What entities (human and machine) will have access to VPN(s)?
    - Nuvla service (official and on-premise)
    - NuvlaBox machines running at the edge
    - Proxy services for edge/cloud services
    - Humans individually and within an organization

 - How are the VPNs segmented? Who grants access?

 - How are the entities grouped?

 - Will any entities have access to more than one VPN? 
    - At least Nuvla must be present in all VPNs.
    - Perhaps human clients may want to access multiple VPNs.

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

[WireGuard](https://www.wireguard.com/) claims to be an "extremely
simple yet fast modern VPN". It emphasizes simple configuration and a
small footprint.

The biggest difference from OpenVPN and IPSec is the use of SSH-like
key pairs to identify clients and servers within the VPN. With
Wireguard each peer (clients and servers differ only in configuration)
generates its own private key and then shares a derived public key
with other peers. This scheme greatly simplifies the key distribution
problem, as only public keys need to be shared over the network.

The configuration of a peer consists essentially of a list of other
accepted peers (identified with their public keys) and the IP
addresses associated with those peers. The configuration acts
simultaneously as both an access control list and a routing table.

As a test, I (Cal) set up a Wireguard peer in an Exoscale VM that acted as a
server. I then setup other peers as clients:

 - Another Exoscale VM
 
 - Raspberry Pi connected through my laptop
 
 - iPhone
 
 - Android telephone

I ran an nxinx server on the Raspberry Pi. The server was visible from
all the other devices connected to the VPN.

## Positive Aspects

 - Configuration was indeed simple and straightforward
 
 - Key generation and management was easy
 
 - Networking worked with standard OS commands
 
 - No need for dynamic manipulation of firewall rules or external
   routing tables

 - Official distributions exist for all interesting (for us)
   platforms, including arm64 (probably also arm, but not checked)

## Negative Aspects

 - Code is marked a "pre-production" because it is lacking an complete
   security audit

 - The Wireguard kernel module must be loaded in the host machine's
   kernel; this module is tied to the exact version of the kernel
   being used.

## Follow Up

After the discussion someone will have to draw sequence diagram with all stakeholders human/machine, actions, where data are stored, which data are shared and the team will agree later on it before starting the implementation.

This will help to: not forget something, to imagine what need to be taken into account when we generate access for human, adding NuvlaBox to an organization, and the impact on the configuration on every nodes.

