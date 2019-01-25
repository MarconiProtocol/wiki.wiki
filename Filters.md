# Intro

With smart packet contracts on the Marconi Network, developers have the ability to run smart contracts against network packets to do smart routing and packet processing. This provides a platform where developers can create decentralized network security and management applications using smart packet contracts.

Smart Packet Contract data will be stored in mesh chains as described in the [white paper](https://docsend.com/view/5zragmb) to help offload data from the global chain. While mesh chains are under development, a preview of Smart Packet Contracts is being made available now so developers can start experimenting with networking applications. In this preview version the smart packet contracts are stored locally off-chain as stand-alone golang plugins to avoid polluting the global chain. These smart packet contracts still provide powerful networking features like support for packet filters that can intelligently block or allow individual network packets. These filters enable developers to create applications such as intelligent firewalls for securing network traffic. 

In the future, additional APIs will be released for increased functionality like packet inspection which can enable other applications like intrusion detection and prevention systems (IDS/IPS), anti-malware and anti-virus protection. Filtering performance will also be greatly improved in a future update when [BPF](https://en.wikipedia.org/wiki/Berkeley_Packet_Filter) is integrated into the protocol.

# Sample Marconi Filters

As part of the preview several different network filters are available now to run on your network.

### Blockchain Traffic Filter
Anyone who operates a network of blockchain nodes needs robust security to [ensure that their network isn't compromised](https://github.com/MarconiProtocol/wiki/wiki/Sample-Use-Cases#securing-blockchain-deployments). The Marconi Network Filters stop attacks by ensuring that only blockchain traffic is flowing across a blockchain network. 

[Download the Bitcoin Network Filter](https://github.com/MarconiProtocol/wiki/wiki/Releases#bitcoin-filter)

[Download the Ethereum Network Filter](https://github.com/MarconiProtocol/wiki/wiki/Releases#ethereum-filter)

### ICMP Filter
One of the most common ways that attackers discover potential targets on the internet is to ping IP address after IP address until they get a response. When a machine responds that paints them as a target since if they're responding to ping then other ports may be open as well. The Marconi Network Filter can block all ICMP (ping) requests so that a node is hidden.

[Download the ICMP Network Filter](https://github.com/MarconiProtocol/wiki/wiki/Releases#icmp-filter)

# Using a Marconi Filter

1. Create a Marconi Network
    Use the [Setup](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions) and [Network Creation](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network) to create a network.

2. Create a filters directory

    ```
    # mkdir /opt/marconi/bin/filters
    ```

3. Download the network filter from the [releases page](https://github.com/MarconiProtocol/wiki/wiki/Releases#network-filters) to the filters directory

    ```
    # cd /opt/marconi/bin/filters
    # wget http://filters.marconi.download/icmp_filter.so
    ```

4. Toggle the filters flag

    ```
    vim /opt/marconi/etc/marconid/config.yml
    ```

    Change the `packetFiltersEnabled` flag to true

5. Restart mcli

    If mcli is running, then exit and restart it.

    ```
    $ exit
    # mcli -console
    $ $ process
    $ run_gmeth
    $ run_middleware
    $ run_marconid
    ```

    If you run into any issues enabling or disabling the filters please see the [FAQ](https://github.com/MarconiProtocol/wiki/wiki/FAQ#network-filters)


# Creating a Marconi Filter

## Interface

#### Definition
The filter interface is defined by a single function `Execute` and has two arguments:
 1. `gopacket.Packet` ([gopacket godocs](https://godoc.org/github.com/google/gopacket)): the packet received from the net codec. 
 2. `m_packet_filter.FilterResponse`: used to return information back to the net codec.

The packet will be dropped or accepted depending on the `Status` set by the filter.

```
type Filter interface {
	Execute(gopacket.Packet, *FilterResponse)
}
 
//  Response that the filter can use to pass information back to the filter manager
type FilterResponse struct {
	Msg     string
	Status  Action
}

// Either accept or drop a packet that is coming through the filter
type Action int
const(
	ACCEPT Action = iota  // 0
	DROP                  // 1
)
```

Additional details can be found in the [SDK Repository](https://git.marconi.org/marconiprotocol/sdk).

## Sample Code

The following filter drops all ICMP requests:

```
package main

import (
  "github.com/google/gopacket"
  "github.com/google/gopacket/layers"
  "git.marconi.org/marconiprotocol/sdk/packet/filter"
)

type icmpFilter int
var Filter icmpFilter

func (t icmpFilter) Execute(p gopacket.Packet, response *m_packet_filter.FilterResponse) {
  if icmpLayer := p.Layer(layers.LayerTypeICMPv4); icmpLayer != nil {
    response.Msg = "ICMP Traffic"
    response.Status = m_packet_filter.DROP
    return
  }
  response.Status = m_packet_filter.ACCEPT
  response.Msg = "accept"
}

```

The following filter secures a blockchain network by blocking all non-Bitcoin traffic.

The bitcoin protocol uses TCP port 8333 by default for communication between nodes on the mainnet.   
Thus creating a filter to allow only packets using the Transmision Control Protocol (TCP) with source or destination port 8333 will ensure only bitcoin traffic is allowed to your node.

```
func (t btcFilter) Execute(p gopacket.Packet, response *m_packet_filter.FilterResponse) {
    // Check the packet for TCP information
    if tcpLayer := p.Layer(layers.LayerTypeTCP); tcpLayer != nil {
        tcp, _ := tcpLayer.(*layers.TCP)
        // Check destination or source port is 8333
        if tcp.DstPort == 8333 || tcp.SrcPort == 8333 {
            // Set the status to ACCEPT, which informs the net codec to allow the packet to continue through
            response.Status = m_packet_filter.ACCEPT
            return
        }
    } 
    // Drop everything else
    response.Msg = "Dropping non-bitcoin traffic"
    response.Status = m_packet_filter.DROP
}
```

# Walk Through Guides

* [Create your first filter](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Filter)
* [Deep Packet Inspection with Marconi Filters for TLS](https://github.com/MarconiProtocol/wiki/wiki/Deep-Packet-Inspection)
