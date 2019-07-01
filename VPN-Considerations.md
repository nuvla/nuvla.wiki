
## Motivation

### Primary Purpose

The primary purpose for integrated VPN support into the Nuvla ecosystem is to **simplify the network configuration** to facilitate access to services running on the edge.

Without a VPN, access to edge services is challenging because in most deployment scenarios the edge device "owner" cannot make any (significant) changes to the local network configuration. Moreover, the edge network is usually severely restricted in the number of open, outbound ports; direct inbound connections are usually forbidden.

Fortunately, almost all networks provide outbound (with return) connections on a few well known ports. These can be reused for the VPN to allow the edge device to be seen with no or minimal changes to the local network. At a minimum, a single known port (with return) is required for a VPN to function.

Full integration of a VPN in the Nuvla ecosystem requires:

 - The ability to add clients (human, machines, and services) dynamically to the VPN configuration(s),
 - Automated (or semi-automated) management of credentials, and
 - Automated (or semi-automated) management of local IP addresses.

The secure storage of the credentials is an important concern in any design.
 
### Secondary Purpose

All native communication between services is encrypted and secured via SSL (usually over HTTPS). Consequently, the encryption that a VPN provides is not technically necessary. However, the VPN could provide an additional layer of security to further protect communications.

## Entities

There are a number of entities within the Nuvla ecosystem that must have access to VPNs providing network access to edge devices:

 - **Nuvla service**: The central Nuvla service, whether the SaaS run by SixSq or an on-premise installation, must participate in all VPNs providing access to the NuvlaBox machines it manages. The API interactions to deploy containers and to monitor them must pass through the VPNs. 

 - **NuvlaBox machines**: The devices running at the edge must have access to a VPN to allow access to any user or system services running there. Notably access to the CoE API is required.

 - **Proxies**: In some cases, organizations may not want to manage VPN certificates for accessing edge services. In this case, proxies for edge/cloud services can be deployed. These obviously require access to the VPN for a given edge device.

 - **People**: Humans either initiate actions on the edge or consume services there. As a result, they (or more precisely their devices: laptops, tablets, phones) must be connected to the edge VPN(s).

Primarily, an organization will deploy a fleet of edge devices to be controlled through a single (SaaS or on-premise) Nuvla instance. The fleet, Nuvla instance, and people accessing the edge devices naturally form a group that maps to a single, logical VPN, with its own set of managed IP addresses.

At any given time, an edge device or a person is attached to a single VPN. A Nuvla instance will manage fleets for multiple organizations and consequently, the instance must simultaneously be a member of multiple VPNs. 

## Routing

For smaller NuvlaBox machines, the default routing will be to send all non-local trafic through the VPN.

Larger NuvlaBox machines, proxies, and people's devices will need to be able to separate VPN traffic from traffic targeting (public) services outside of the VPN. This configuration avoids having unnecessary traffic pass through the VPN. To achieve this however, the firewall surrounding these entities must allow direct outbound/return access to Internet services.

The Nuvla service must participate in all defined VPNs. It must be configured such that specific network address ranges are routed to the corresponding VPN service/peer/client. All other traffic will be routed normally through the standard network connection.

## VPN Evaluation Questions

### Credential Management

 - What types of credentials are used?
 - Who manages the VPN credentials? Who's responsible for them?
 - Where are private/sensitive credentials generated?
 - Where are private/sensitive credentials stored? How (clear, encrypted, etc.)?
 - How are private/sensitive credentials transmitted to clients? 

### Address Management

 - How are addresses for VPNs handled?
 - Any need or benefit in using IPv6? IPv4?
 - What traffic passes through/around the VPN?

### Configuration Management

 - Who manages the VPN configuration? Who's responsible for it? 
 - Where is the "truth" of the VPN configuration stored?

### Implementations/Technologies

 - Resource requirements for the technology?  Can run on Raspberry Pi?
 - What are the requirements for performance? 
 - Does the technology need to run on "bare" metal or can it be fully containerized?
 - Does the technology support both IPv4 and IPv6?

## Evaluations

### IPsec (Swan)

[IPsec](https://en.wikipedia.org/wiki/IPsec) provides a suite of protocols for securing communications at the IP Packet layer. There are many VPN implementations based on the IPsec protocols. One such implementation is [strongSwan](https://www.strongswan.org/).

### OpenVPN

[OpenVPN](https://openvpn.net/) is probably the most well known Open Source VPN implementation.

### WireGuard

[WireGuard](https://www.wireguard.com/) claims to be an "extremely simple yet fast modern VPN". It emphasizes simple configuration and a small footprint.

The biggest difference from OpenVPN and IPSec is the use of SSH-like key pairs to identify clients and servers within the VPN. With Wireguard each peer (clients and servers differ only in configuration) generates its own private key and then shares a derived public key with other peers. This scheme greatly simplifies the key distribution problem, as only public keys need to be shared over the network.

The configuration of a peer consists essentially of a list of other accepted peers (identified with their public keys) and the IP addresses associated with those peers. The configuration acts simultaneously as both an access control list and a routing table.

#### Implementation Sketch

Nuvla resources:

 - `vpn-public-key`: A WireGuard public key created either by template with just the public key or by one which will generate a private/public key pair. This is very similar to the SSH public key credential from SlipStream. If the private key is generated, it will be returned to the client in the response. The private key will never be stored on the server. An associated `user-identifier` resource should also be created that maps the `vpn-public-key` to a user. 

 - `vpn`: This is a grouping resource that acts like the infrastructure-service-group resource, dynamically collecting all `vpn-entry` resources referencing the `vpn` resource. This will need a few additional attributes, such as the range of addresses assigned to the VPN. 

 - `vpn-entry`: This is a single entry in the `vpn` that contains a reference to the `vpn-public-key` and the associated IP address(es). The `parent` attribute defines the associated `vpn`.

Retrieving the `vpn` resource (and resolving the references within) will provide all the information necessary to configure the peers within the VPN. The VPN server itself will use all entries, while the other entities will simply use the entry associated with its own identity. Note that Nuvla itself will have a public/private key pair associated with it. The private key could be distributed as a Docker secret.

#### Evaluation Questions

#### Testing

As a test, I (Cal) set up a Wireguard peer in an Exoscale VM that acted as a
server. I then setup other peers as clients:

 - Another Exoscale VM
 
 - Raspberry Pi connected through my laptop
 
 - iPhone
 
 - Android telephone

I ran an nginx server on the Raspberry Pi. The server was visible from
all the other devices connected to the VPN.

#### Positive Aspects

 - Configuration was indeed simple and straightforward
 
 - Key generation and management was easy
 
 - Networking worked with standard OS commands
 
 - No need for dynamic manipulation of firewall rules or external
   routing tables

 - Official distributions exist for all interesting (for us)
   platforms, including arm64 (probably also arm, but not checked)

#### Negative Aspects

 - Code is marked a "pre-production" because it is lacking an complete
   security audit

 - The Wireguard kernel module must be loaded in the host machine's
   kernel; this module is tied to the exact version of the kernel
   being used.

## Follow Up

After the discussion someone will have to draw sequence diagram with all stakeholders human/machine, actions, where data are stored, which data are shared and the team will agree later on it before starting the implementation.

This will help to: not forget something, to imagine what need to be taken into account when we generate access for human, adding NuvlaBox to an organization, and the impact on the configuration on every nodes.

