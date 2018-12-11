# Securing Blockchain Deployments

### The Problem

There are multiple ways to contribute to your favorite blockchain project whether it's mining, staking or operating nodes (masternodes, full nodes or lightweight nodes). Regardless of what you're doing these private deployments require an investment of time, money and effort to setup and the last thing you want is for some hacker to come and disrupt it. Unfortunately, if you haven't also invested in securing your blockchain deployment then that risk is very possible. Various attacks have already been seen on [mining software](https://medium.com/@s3yfullah/hacking-cryptocurrency-miners-with-osint-techniques-677bbb3e0157) and the tokens in staking wallets make very attractive targets. The worst part is that you may not even notice if you were hacked since the savvy hacker will just cover their tracks and siphon off a portion of your tokens without you being the wiser. 

Another emerging theme in the crypto community is the potential for sensitive metadata to be exposed through common actions like checking balances, initiating transactions or just receiving block updates. This was [recently called out](https://www.coindesk.com/the-little-known-ways-ethereum-reveals-user-location-data) by Ethereum Core Developer Peter Szilagyi. While metadata may seem harmless, it could be used to expose the physical location of a blockchain deployment which is something most would prefer to avoid.

### How is this solved today?

A quick check on [BitcoinTalk forums](https://bitcointalk.org/index.php?topic=3184091.0) reveal sage advice (sometimes learned the hard way) about using VPNs and Firewalls to secure your deployments. Unfortunately, those are often light on details about which VPN or Firewalls to use or how to configure. This leads to more threads about which ports need to be opened for each blockchain and which should be locked down. Blockchain networks can be protected, but it's messy. One misstep could also result in a false sense of security covering a gaping hole. 

### Secure Mining with the Marconi Protocol

The Marconi Protocol establishes secure connections between all nodes in a network and supports custom filters which can help secure any deployment. With the Marconi Protocol, it's easy to deploy pre-configured filters which serve as a Firewall to block all non-blockchain traffic on your network. That ensures that the only activity happening on your blockchain deployment is the traffic you expect. Any extra ports will be locked down which blocks attackers from accessing your system. With the Marconi Protocol it's also extremely simple to proxy your network traffic to another location to obfuscate your actual location.

### How to Secure Setup

Let's say you have a few nodes operating out of your facility and want to protect it from attackers and metadata leaks using the Marconi Protocol.

**Requirements**
FILL ME IN

**Steps**
FILL ME IN

Need more help? Check out the Forum for more tips or reach out on Telegram.

# Connecting Branch Offices

### The Problem

Many businesses today operate from multiple locations. These can be retailers, restaurants, or service companies that operate locations in the same market. Corporations, of course, also have multiple locations and it's only becoming more common. With the increase in globalization many companies opt to have local offices to better understand the market. Companies based in major cities opt to open offices in other regions with lower cost of living and less competitive labor markets. The rise of remote workers has also motivated a large shift to a world where there's no longer just one office. With all of the branch offices opening there's a greater need to securely connect them in a way that's easy to manage and can rapidly scale as more branch offices open.

### How is this solved today?

Previously, businesses connected their branch offices with fiber connections, but these are expensive, take months to install and require long term contracts. Today, more and more organizations are taking advantage of the public internet and technologies such as VPN and SD-WAN to connect their branch locations. However, many of these solutions require expensive hardware or licenses to setup and maintain or have so many options that it's possible to inadvertently open a security hole due to a simple misconfiguration.

### Connecting with the Marconi Protocol

The Marconi Protocol offers a simple, free and open source solution for connecting any number of branch offices. With the Marconi Protocol, each connection is secured with mutating AES keys for extra security and can be configured as a mesh network for greater resiliency in case a hub goes down. All endpoints are secured with XXX-bit certificates instead of usernames & passwords which can be easily cracked. 

### How to Connect
Let's say you have an office in San Francisco, Seattle and New York and want to connect each one to each other so if one site goes down the other two can still talk to each other. 

**Requirements**
FILL ME IN

**Steps**
FILL ME IN

Need more help? Check out the Forum for more tips or reach out on Telegram.

# Network Access Control

### The Problem

It's safe to say that just about every organization has online resources they want to protect. This may be a production or staging environment, an HR system like WorkDay, a CRM like SalesForce or data warehouse like SnowFlake. For each of these systems, it's likely that only select individuals within the organization have access to the sensitive information and most companies would like to keep it that way. It's also safe to say that every organization has employee turnover so employee offboarding must be carefully managed to ensure that the sensitive information stays protected. 

### How is this solved today?

Today, this is typically solved by an IT admin having a list of all the protected resources that employees have access to. When an employee offboards, the IT admin must go through and remove user access for each system one by one. This is both time consuming and error prone since one missed system could result in the employee retaining access beyond their tenure at the company. 

A more savvy organization may put all of the secure resources behind a gateway and then require employees to use a VPN to connect to the gateway. This drastically reduces the number of systems that need to be disabled, but typically means that a VPN account still needs to be disabled when an employee leaves.

### Managing access with the Marconi Protocol

The Marconi Protocol offers a simple, free and open source solution for securing any number of protected resources and simultaneously streamlining the off boarding process. With the Marconi Protocol IT admins can easily create a secure gateway that's in front of all protected resources. In order for a user to access the gateway they would need to connect to a private Marconi Network over a secure mPipe which can be easily disabled when the employee leaves. To make this offboarding process as simple as possible Marconi can integrate with existing directory service systems like G-Suite so when a G-Suite account is disabled their Marconi Network access is automatically disabled at the same time which cuts off all access to the secure gateway. Now, there's nothing to forget when offboarding a user. 

### How to Manage

- Install marconi on a secure gateway
- Configure your firewall or IP whitelists so only that gateway has access
- Install Marconi on each individual node and create an mpipe

**Requirements**
FILL ME IN

**Steps**
FILL ME IN

Need more help? Check out the Forum for more tips or reach out on Telegram.
