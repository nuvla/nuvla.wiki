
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
 - Does the technology support both IPv4 and IPv6?
 - Any need or benefit in using IPv6? IPv4?
 - What traffic passes through/around the VPN?

### Configuration Management

 - Who manages the VPN configuration? Who's responsible for it? 
 - Where is the "truth" of the VPN configuration stored?

### Implementations/Technologies

 - Resource requirements for the technology?  Can run on Raspberry Pi?
 - What are the requirements for performance? 
 - Does the technology need to run on "bare" metal or can it be fully containerized?

## Business considerations

One important and non-technical consideration is the maturity of the VPN solution. Even thought we might not be primarily using the VPN system for its security features, in terms of communication and marketing, explaining that it doesn’t matter if our VPN solution is not mature is a very subtle and complex point to put across. Therefore, maturity of the solution must weigh in.

## Evaluations

 - [[IPsec/StrongSwan|VPN StrongSwan]]
 - [[OpenVPN|VPN OpenVPN]]
 - [[WireGuard|VPN WireGuard]]

## Follow Up

After the discussion someone will have to draw sequence diagram with all stakeholders human/machine, actions, where data are stored, which data are shared and the team will agree later on it before starting the implementation.

This will help to not forget something, to imagine what need to be taken into account when we generate access for human, adding NuvlaBox to an organization, and the impact on the configuration on every nodes.
