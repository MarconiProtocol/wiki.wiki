# Connecting Hybrid Clouds

### The Problem
If your organization is using cloud hosted services today, there's a good chance that you're using more than one provider. Sometimes this is because a single cloud provider is missing important products or services so some mixing and matching is required. In other cases, the motivation is cost driven because not all providers have the same pricing. Other organizations may bring another cloud provider into the fold to reduce their dependence on a single provider. 

No matter the reason that necessitates a multi-cloud or hybrid setup, the networking challenges that are associated with it are almost always the same. Instances in each cloud provider are typically in their own private network and can't see each other (let alone communicate) without significant routing or firewall configurations. Each instance essentially lives in a silo without any interconnection. If the instances do get bridged, it's an entirely different challenge to make sure that communication is secure and safe from attacks such as eavesdropping or man in the middle. 

### How is this solved today?
Multi-Cloud setups are increasingly popular so people have certainly tried to tackle some of these issues. If there are sufficient resources, some teams spin up NAT's or VPNs to try and bridge each network, but that means there's one more service to configure and maintain and yet another point of failure. VPNs, created for the age of static data centers, rather than the elastic topologies that cloud hosting enables, don't always scale well depending on how many different sites are being bridged. Additionally, if your VPN setup funnels all traffic through a single corporate headquarters as many do today, then there could also be extra latency involved as traffic is forced through an extra hop. All of these solutions typically require additional hardware or complex configuration changes. Some cloud providers like AWS offer their own solutions like DirectConnect, but these all come at an additional cost.

Kubernetes was developed to abstract away some of the challenges of working with multiple cloud providers, but still suffers from networking challenges. Istio, a Kubernetes service mesh designed to streamline inter-service communication, was developed at higher layers of the networking stack and is only now adding support for things like UDP traffic. 

### Connecting with the Marconi Protocol
The Marconi Protocol offers a much simpler software based solution for bridging cloud providers into a flat network where each node can securely peer with every other node in the network, regardless of geographic location, cloud provider, or even whether it's a shared/dedicated/container instance. It's now possible possible to create and manage an overlay network that is completely agnostic of the underlying network architecture. Additionally, each Marconi Network has a built in DHCP server which creates a private IP address for each node in the network to peer as if they are sitting right next to each other in the same data center. Marconi's support for mesh networking enables peer to peer connections to minimize latency and all communication is secured end to end which eliminates the need for a separate VPN. 



### Steps for Bridging Cloud Providers
Note that only OpenStack cloud providers are supported for this use case right now. If you're using AWS additional documentation will be released shortly for bridging AWS and other cloud providers.

1. Firewall Setup
    1. Ensure that the following ports are open on each cloud instances
        * TCP: 24802, 28902, 10004, 23200, 24000-31919, 22
        * UDP: 24000-31919
            * Depending on which cloud provider you're using this may not be necessary. Refer to this [guide](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#ovh) to lookup the cloud provider that you're using today.

2. Node Setup
    1. Follow the [setup instructions](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions) to install Marconi on each cloud instance.
    2. Make note of the **pubKeyHash** that is created for each node so you can add that to the network in the following steps.

3. Network Setup
    1. Create a network using [this guide](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network).  Reference the **pubKeyHashes** from Step 2 when adding nodes to your new network.



# Connecting Branch Offices

### The Problem

Many businesses today operate from multiple locations. These can be retailers, restaurants, or service companies that operate locations in the same market. Corporations, of course, also have multiple locations and it's only becoming more common. With the increase in globalization many companies opt to have local offices to better understand the market. Companies based in major cities may opt to open offices in other regions with lower cost of living and less competitive labor markets. The rise of remote workers has also motivated a large shift to a world in which there's no longer a single office. With all of the branch offices opening there's a greater need to securely connect them in a way that's easy to manage and can rapidly scale as more branch offices open.

### How is this solved today?

Previously, businesses connected their branch offices with fiber connections, but these are expensive, take months to install and require long term contracts. Today, more and more organizations are taking advantage of the public internet and technologies such as VPN and SD-WAN to connect their branch locations. However, many of these solutions require expensive hardware or licenses to setup and maintain or have so many options that it's possible to inadvertently open a security hole due to a simple misconfiguration.

### Connecting with the Marconi Protocol

The Marconi Protocol offers a simple solution for connecting any number of branch offices. With the Marconi Protocol, each connection is secured with mutating AES keys for extra security and can be configured as a mesh network for greater resiliency in case a hub goes down. All endpoints are secured with asymmetric key identities  keys instead of usernames & passwords which can be easily cracked. 

### Steps for Connecting Nodes

1. Firewall Setup
    1. Ensure that the following ports are open on each machine
        * TCP: 24802, 28902, 10004, 23200, 24000-31919, 22
        * UDP: 24000-31919

2. Node Setup
    1. Follow the [setup instructions](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions) to install Marconi on each node.
    2. Make note of the **pubKeyHash** that is created for each node so you can add that to the network in the following steps.

3. Network Setup
    1. Create a network using [this guide](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network). Reference the **pubKeyHashes** from Step 2 when adding nodes to your new network.


# Securing Blockchain Deployments

### The Problem

There are multiple ways to contribute to your favorite blockchain project whether it's mining, staking or operating nodes (masternodes, full nodes or lightweight nodes). Regardless of what you're doing, these private deployments require an investment of time, money and effort to set up so the last thing you want is to fall victim to hackers. Unfortunately, if you haven't also invested in securing your blockchain deployment then that risk is very possible. Various attacks have already been seen on [mining software](https://medium.com/@s3yfullah/hacking-cryptocurrency-miners-with-osint-techniques-677bbb3e0157) and the tokens in staking wallets make very attractive targets. You may not even realize you have been hacked since savvy hackers are careful to cover their tracks and siphon only a portion of your tokens without you noticing. 

Another emerging theme in the crypto community is the potential for sensitive metadata to be exposed through common actions like checking balances, initiating transactions or just receiving block updates. This was [recently called out](https://www.coindesk.com/the-little-known-ways-ethereum-reveals-user-location-data) by Ethereum Core Developer Peter Szilagyi. While metadata may seem harmless, it could be used to expose the physical location of a blockchain deployment which is something most would prefer to avoid.

### How is this solved today?

A quick check on [BitcoinTalk forums](https://bitcointalk.org/index.php?topic=3184091.0) reveals sage advice (sometimes learned the hard way) about using VPNs and Firewalls to secure your deployments. Unfortunately, those are often light on details about which VPN or Firewalls to use or how to configure. This leads to more threads about which ports need to be opened for each blockchain and which should be locked down. Blockchain networks can be protected, but it's messy. One misstep could also result in a false sense of security covering a gaping hole. 

### Secure Mining with the Marconi Protocol

The Marconi Protocol establishes secure connections between all nodes in a network and supports custom filters which can help secure any deployment. With the Marconi Protocol, it's easy to deploy pre-configured filters which serve as a Firewall to block all non-blockchain traffic on your network. That ensures that the only activity happening on your blockchain deployment is the traffic you expect. Any extra ports will be locked down which blocks attackers from accessing your system. With the Marconi Protocol it's also extremely simple to proxy your network traffic to another location to obfuscate your actual location.

### Steps for Securing a Network

1. Firewall Setup
    1. Ensure that the following ports are open on each machine
        * TCP: 24802, 28902, 10004, 23200, 24000-31919, 22
        * UDP: 24000-31919

2. Node Setup
    1. Follow the [setup instructions](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions) to install Marconi on each node in your blockchain network.
    2. Make note of the **pubKeyHash** that is created for each node so you can add that to the network in the following steps.

3. Network Setup
    1. Create a network using [this guide](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network). Reference the **pubKeyHashes** from Step 2 when adding nodes to your new network.

4. Network Filter Setup
    1. Copy the BTC Filter to the `/opt/marconid/bin directory` on every node.
    2. Enable the network filter by toggling the `packetFiltersEnabled` flag in `/etc/marconi/marconid/config.yml` on each node