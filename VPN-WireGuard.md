
[WireGuard](https://www.wireguard.com/) claims to be an "extremely simple yet fast modern VPN". It emphasizes simple configuration and a small footprint.

The biggest difference from OpenVPN and IPSec is the use of SSH-like key pairs to identify clients and servers within the VPN. With Wireguard each peer (clients and servers differ only in configuration) generates its own private key and then shares a derived public key with other peers. This scheme greatly simplifies the key distribution problem, as only public keys need to be shared over the network.

The configuration of a peer consists essentially of a list of other accepted peers (identified with their public keys) and the IP addresses associated with those peers. The configuration acts simultaneously as both an access control list and a routing table.

# Implementation Sketch

Nuvla resources:

 - `vpn-public-key`: A WireGuard public key created either by template with just the public key or by one which will generate a private/public key pair. This is very similar to the SSH public key credential from SlipStream. If the private key is generated, it will be returned to the client in the response. The private key will never be stored on the server. An associated `user-identifier` resource should also be created that maps the `vpn-public-key` to a user. 

 - `vpn`: This is a grouping resource that acts like the infrastructure-service-group resource, dynamically collecting all `vpn-entry` resources referencing the `vpn` resource. This will need a few additional attributes, such as the range of addresses assigned to the VPN. 

 - `vpn-entry`: This is a single entry in the `vpn` that contains a reference to the `vpn-public-key` and the associated IP address(es). The `parent` attribute defines the associated `vpn`.

Retrieving the `vpn` resource (and resolving the references within) will provide all the information necessary to configure the peers within the VPN. The VPN server itself will use all entries, while the other entities will simply use the entry associated with its own identity. Note that Nuvla itself will have a public/private key pair associated with it. The private key could be distributed as a Docker secret.

# VPN Evaluation Questions

## Credential Management

 - What types of credentials are used?
    - The credentials resemble SSH credentials.
    - A private key is generated via the Curve25519 algorithm.
    - The public key is derived from the private key and can be shared freely with others.
 - Who manages the VPN credentials? Who's responsible for them?
    - The client is responsible for safeguarding the private key.
    - Any actor in the ecosystem can see and manage the public keys. 
 - Where are private/sensitive credentials generated?
    - Generally by the client, although it could be done by a server (e.g. Nuvla) as well.
 - Where are private/sensitive credentials stored? How (clear, encrypted, etc.)?
    - Stored by the client within the WireGuard configuration file.
 - How are private/sensitive credentials transmitted to clients?
    - The most secure option is to have clients generate their own private keys.
    - For convenience, a server could generate the private keys, but not store them.  

## Address Management

 - How are addresses for VPNs handled?
    - Each peer in the VPN is assigned one or more addresses. The addresses or address ranges for a peer must be unique.
 - Does the technology support both IPv4 and IPv6?
    - WireGuard can manage and use both IPv4 and IPv6 addresses.
    - It can encapsulate IPv4 inside IPv6 and vice versa, so the client can use either without having to have, for example, an IPv6 connection.
 - Any need or benefit in using IPv6? IPv4?
    - Using IPv6 local addresses makes it easy to avoid address conflicts and provide a large number of groups/addresses.
 - What traffic passes through/around the VPN?
    - WireGuard routes requests via the assigned addresses. 
    - Addresses not configured for WireGuard will not be routed through the WireGuard network interface.

### Configuration Management

 - Who manages the VPN configuration? Who's responsible for it? 
    - In the implementation sketch, all configuration data is held by Nuvla.
    - Each peer in the VPN would need to recover that data to configure itself.
 - Where is the "truth" of the VPN configuration stored?
    - The "truth" is the data in Nuvla.
    - This data is backed up along with all the other service state.

## Implementations/Technologies

 - Resource requirements for the technology?  Can run on Raspberry Pi?
    - WireGuard is designed to be very lightweight (~5k lines of code in total).
    - Binaries exist for all interesting platforms and it runs easily on a RPi 3B.
 - What are the requirements for performance?
    - Not specified in the documentation, but seeing it runs well on a RPi, the requirements are minimal.
    - The protocol itself is intended to be very lightweight, sending packets only when necessary.
 - Does the technology need to run on "bare" metal or can it be fully containerized?
    - WireGuard requires its kernel module to be installed in the OS.
    - It can run within a container so long as the host OS has this kernel module. 
    
# Testing

As a test, Cal set up a Wireguard peer in an Exoscale VM that acted as a server. Other peers were configured as clients:

 - Another Exoscale VM
 
 - Raspberry Pi connected through a laptop
 
 - iPhone
 
 - Android telephone

An nginx server on the Raspberry Pi was visible from all the other devices connected to the VPN.

There are libraries available that would allow the generation of the public/private WireGuard keys on the Nuvla server. 

In the case where the private key is generated by Nuvla, it is also possible to provide a QR code to configure the WireGuard clients (e.g. phones, tablets) easily. 

# Positive Aspects

 - Configuration was indeed simple and straightforward
 
 - Key generation and management was easy
 
 - Networking worked with standard OS commands
 
 - No need for dynamic manipulation of firewall rules or external
   routing tables

 - Official distributions exist for all interesting (for us)
   platforms, including arm64 (probably also arm, but not checked)

# Negative Aspects

 - Code is marked a "pre-production" because it is lacking an complete
   security audit.

 - The Wireguard kernel module must be loaded in the host machine's
   kernel.

 - This kernel module is tied to the exact version of the kernel
   being used, although it is easy to install.
