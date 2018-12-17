# Connecting Hybrid Clouds

### The Problem

If your organization is using cloud hosted services today, there's a good chance that you're using more than one provider. Sometimes this is because a single cloud provider may not offer all of the products or services that are needed so some mixing and matching is required. In other cases, the motivation is cost driven because not all providers have the same pricing. Other organizations may bring another cloud provider into the fold for redundancy so to reduce their dependence on a single provider. 

No matter the reason that necessitates a hybrid or multi-cloud setup, the networking challenges that are then introduced are almost always the same. Each cloud provider typically has it's own private range of IP addresses so now the services that were once housed within a single data center are dispersed across multiple providers, each with their own IP address range. Not only does this make communication across services much more difficult, but it also complicates network management services like firewalls and load balancing as these systems are usually designed for a much simpler topology where everything can be assumed to be housed in a single network. 

### How is this solved today?
Multi-Cloud setups are increasingly popular so people have certainly tried to tackle some of these issues. Typically, teams will try to just leverage their existing network infrastructure for their multi-cloud deployment, but that's unlikely to be successful because the networks just aren't the same. If there are sufficient resources, some teams spin up NAT's or VPNs to try and bridge each network, but that means there's one more service to configure and maintain and yet another point of failure. VPNs in particular don't always scale well depending on how many different cloud providers and regions you're trying to bridge. If your VPN setup funnels all traffic through a single corporate headquarters as many do today, then there could also be extra latency involved as traffic is forced through an extra hop.


### Connecting with the Marconi Protocol
The Marconi Protocol offers a much simpler solution for bridging cloud providers into a flat mesh network where each node can securely peer with every other node in the network, regardless of where that node lives and which cloud provider is being used. Each Marconi Network has a built in DHCP server which creates a private IP address for each node in the network without requiring any additional setup. Existing network services like firewalls and load balancers no longer require extra configuration to work across different networks. The mesh architecture enables peer to peer connections to minimize latency and all communication is secured through which eliminates the need for a separate VPN. It's now possible possible to create and manage an overlay network that is completely agnostic of the underlying network architecture and all the nuances of the underlying cloud providers' network architecture. 


### Steps for Bridging Cloud Providers
1. Firewall Setup
    1. Ensure that the following ports are open on each cloud instances
        * TCP: 24802, 28902, 10004, 23200, 24000-31919, 22
        * UDP: 24000-31919
            * Depending on which cloud provider you're using this may not be necessary. Refer to this [guide](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#ovh) to lookup the cloud provider that you're using today.

2. Node Setup
    1. Follow the [setup instructions](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions) to install Marconi on each cloud instance.
    2. Make note of the **pubKeyHash** that is created for each node so you can add that to the network in the following steps.

3. Network Setup
    1. Follow the [Create a Network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network) guide to create a network. Reference the **pubKeyHashes** from Step 2 when adding nodes to your new network.



# Connecting Branch Offices

### The Problem

Many businesses today operate from multiple locations. These can be retailers, restaurants, or service companies that operate locations in the same market. Corporations, of course, also have multiple locations and it's only becoming more common. With the increase in globalization many companies opt to have local offices to better understand the market. Companies based in major cities opt to open offices in other regions with lower cost of living and less competitive labor markets. The rise of remote workers has also motivated a large shift to a world where there's no longer just one office. With all of the branch offices opening there's a greater need to securely connect them in a way that's easy to manage and can rapidly scale as more branch offices open.

### How is this solved today?

Previously, businesses connected their branch offices with fiber connections, but these are expensive, take months to install and require long term contracts. Today, more and more organizations are taking advantage of the public internet and technologies such as VPN and SD-WAN to connect their branch locations. However, many of these solutions require expensive hardware or licenses to setup and maintain or have so many options that it's possible to inadvertently open a security hole due to a simple misconfiguration.

### Connecting with the Marconi Protocol

The Marconi Protocol offers a simple, free and open source solution for connecting any number of branch offices. With the Marconi Protocol, each connection is secured with mutating AES keys for extra security and can be configured as a mesh network for greater resiliency in case a hub goes down. All endpoints are secured with XXX-bit certificates instead of usernames & passwords which can be easily cracked. 

### Steps for Connecting Nodes

1. Firewall Setup
    1. Ensure that the following ports are open on each machine
        * TCP: 24802, 28902, 10004, 23200, 24000-31919, 22
        * UDP: 24000-31919

2. Node Setup
    1. Follow the [setup instructions](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions) to install Marconi on each node.
    2. Make note of the **pubKeyHash** that is created for each node so you can add that to the network in the following steps.

3. Network Setup
    1. Follow the [Create a Network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network) guide to create a network. Reference the **pubKeyHashes** from Step 2 when adding nodes to your new network.


# Securing Blockchain Deployments

### The Problem

There are multiple ways to contribute to your favorite blockchain project whether it's mining, staking or operating nodes (masternodes, full nodes or lightweight nodes). Regardless of what you're doing these private deployments require an investment of time, money and effort to setup and the last thing you want is for some hacker to come and disrupt it. Unfortunately, if you haven't also invested in securing your blockchain deployment then that risk is very possible. Various attacks have already been seen on [mining software](https://medium.com/@s3yfullah/hacking-cryptocurrency-miners-with-osint-techniques-677bbb3e0157) and the tokens in staking wallets make very attractive targets. The worst part is that you may not even notice if you were hacked since the savvy hacker will just cover their tracks and siphon off a portion of your tokens without you being the wiser. 

Another emerging theme in the crypto community is the potential for sensitive metadata to be exposed through common actions like checking balances, initiating transactions or just receiving block updates. This was [recently called out](https://www.coindesk.com/the-little-known-ways-ethereum-reveals-user-location-data) by Ethereum Core Developer Peter Szilagyi. While metadata may seem harmless, it could be used to expose the physical location of a blockchain deployment which is something most would prefer to avoid.

### How is this solved today?

A quick check on [BitcoinTalk forums](https://bitcointalk.org/index.php?topic=3184091.0) reveal sage advice (sometimes learned the hard way) about using VPNs and Firewalls to secure your deployments. Unfortunately, those are often light on details about which VPN or Firewalls to use or how to configure. This leads to more threads about which ports need to be opened for each blockchain and which should be locked down. Blockchain networks can be protected, but it's messy. One misstep could also result in a false sense of security covering a gaping hole. 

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
    1. Follow the [Create a Network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network) guide to create a network. Reference the **pubKeyHashes** from Step 2 when adding nodes to your new network.

4. Network Filter Setup
    1. Copy the BTC Filter to the `/opt/marconid/bin directory` on every node.
    2. Enable the network filter by toggling the `packetFiltersEnabled` flag in `/etc/marconi/marconid/config.yml` on each node