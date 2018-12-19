# Intro

With smart packet contracts on the Marconi Network, developers have the ability to run smart contracts against network packets to do smart routing and packet processing. This provides a platform where developers can create decentralized network security and management applications using smart packet contracts.

Smart Packet Contract data will be stored in mesh chains as described in the [white paper](https://docsend.com/view/5zragmb) to help offload data from the global chain. While mesh chains are under development, a preview of Smart Packet Contracts is being made available now so developers can start experimenting with networking applications. In this preview version the smart packet contracts are stored locally off-chain as stand-alone goloang plugins to avoid polluting the global chain. These smart packet contracts still provide powerful networking features like support for packet filters that can intelligently block or allow individual network packets. These filters enable developers to create applications such as intelligent Firewalls for securing network traffic. 

In the future, additional APIs will be released for increased functionality like packet inspection which can enable other applications like intrusion detection and prevention systems (IDS/IPS), anti-malware and anti-virus protection. 

# Network Filters List

As part of the preview several different network filters are available now to run on your network. Each one provides different functionality:

### Bitcoin Traffic Filter
Anyone who operates a network of blockchain nodes needs robust security to [ensure that their network isn't compromised](https://github.com/MarconiProtocol/wiki/wiki/Sample-Use-Cases#securing-blockchain-deployments). The Marconi Network Filters stop attacks by ensuring that only blockchain traffic is flowing across a a blockchain network. 

[Download the Bitcoin Traffic Filter](https://github.com/MarconiProtocol/wiki/wiki/Releases#bitcoin-traffic-filter)

### TLS Filter
Whenever you have a network with any sort of traffic flowing through it you want it to be secure from attacks like snooping, man in the middle attacks, etc. Luckily, there are protocols like SSL TLS that provide secure data encryption for network communication, but earlier versions of these protocols have been compromised and there are now multiple known attacks out in the wild. In 2016, for example, an [exploit called "DROWN" was discovered](https://www.openssl.org/news/secadv/20160301.txt) in SSLv2 which could be used to decrypt traffic where traffic between clients. OpenSSL's recommend solution was to disable SSLv2 in all their SSL/TLS servers. 

Marconi Network Filters can be used to detect what version of TLS traffic is traversing across a network so that the appropriate steps can be taken to subsequently disable the protocol. 

[Download the TLS Filter]()


# Using Network Filters

Just download the network filter and then place them in the `/opt/marconid/bin directory` on any node. 

Network Filters can be enabled and disabled by toggling the `packetFiltersEnabled` flag in `/etc/marconi/marconid/config.yml`

# Creating Network Filters

Please contact testnet@marconi.org for SDK access and additional details info including sample code.