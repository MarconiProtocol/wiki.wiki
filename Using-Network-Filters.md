# Intro

With smart packet contracts on the Marconi Network, developers have the ability to run smart contracts against network packets to do smart routing and packet processing. This provides a platform where developers can create decentralized network security and management applications using smart packet contracts.

Smart Packet Contract data will be stored in mesh chains as described in the [white paper](https://docsend.com/view/5zragmb) to help offload data from the global chain. While mesh chains are under development, a preview of Smart Packet Contracts is being made available now so developers can start experimenting with networking applications. In this preview version the smart packet contracts are stored locally off-chain as stand-alone goloang plugins to avoid polluting the global chain. These smart packet contracts still provide powerful networking features like support for packet filters that can intelligently block or allow individual network packets. These filters enable developers to create applications such as intelligent Firewalls for securing network traffic. 

In the future, additional APIs will be released for increased functionality like packet inspection which can enable other applications like intrusion detection and prevention systems (IDS/IPS), anti-malware and anti-virus protection. 

# Network Filters List

As part of the preview several different network filters are available now to run on your network. Each one provides different functionality:

### Blockchain Traffic Filter
Anyone who operates a network of blockchain nodes needs robust security to [ensure that their network isn't compromised](https://github.com/MarconiProtocol/wiki/wiki/Sample-Use-Cases#securing-blockchain-deployments). The Marconi Network Filters stop attacks by ensuring that only blockchain traffic is flowing across a a blockchain network. There are filters for Bitcoin only traffic, Ethereum only traffic and Litecoin only traffic. 

[Download the Bitcoin Network Filter](https://marconi.org)
[Download the Ethereum Network Filter](https://marconi.org)
[Download the Litecoin Network Filter](https://marconi.org)

### ICMP Filter
One of the most common ways that attackers discover potential targets on the internet is to ping IP address after IP address until they get a response. When a machine responds that paints them as a target since if they're responding to ping then other ports may be open as well. The Marconi Network Filter can block all ICMP (ping) requests so that a node is hidden on from networks. 

[Download the ICMP Network Filter](https://marconi.org)

# Using Network Filters

Just download the network filter and then place them in the `/opt/marconid/bin directory` on any node. 

Network Filters can be enabled and disabled by toggling the `packetFiltersEnabled` flag in `/etc/marconi/marconid/config.yml`

# Creating Network Filters

If you've like to create your own Network Filters refer to [this wiki](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network-Filter).