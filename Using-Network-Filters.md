# Intro

With smart packet contracts, developers have the ability to run smart contracts against network packets to do smart routing and packet processing. The Marconi Network provides a platform where developers can create decentralized networking applications using smart packet contracts.

Smart Packet Contract data will be stored in mesh chains as described in the [white paper](https://docsend.com/view/5zragmb) to help offload data from the global chain. While mesh chains are under development a preview of Smart Packet Contracts is being made available now so developers can start experimenting with networking applications. In this preview version the smart packet contracts are stored locally off-chain as stand-alone goloang plugins to avoid polluting the global chain. These smart packet contracts still provide powerful networking features like support for packet filters that can intelligently block or allow individual network packets. These filters enable developers to create applications such as intelligent Firewalls for securing network traffic. 

In the future, additional APIs will be released for increased functionality like packet inspection which can enable other applications like intrusion detection and prevention systems (IDS/IPS), anti-malware and anti-virus protection. 

# Securing a Network

As part of the preview several different network filters are available now to run on your network. Each one provides different functionality:

### Blockchain Traffic Filter
Anyone who operates a network of blockchain nodes needs robust security to [ensure that their network isn't compromised](https://github.com/MarconiProtocol/wiki/wiki/Sample-Use-Cases#securing-blockchain-deployments). The Marconi Network Filters stop attacks by ensuring that only blockchain traffic is flowing across a a blockchain network. There are filters for Bitcoin only traffic, Ethereum only traffic and Litecoin only traffic. 

[Download the Bitcoin Network Filter](https://marconi.org)
[Download the Ethereum Network Filter](https://marconi.org)
[Download the Litecoin Network Filter](https://marconi.org)

### ICMP Filter
One of the most common ways that attackers discover potential targets on the internet is to ping IP address after IP address until they get a response. When a machine responds that 

### Insecure TLS Filter

To write a smart packet contract using the filter API, developers simply need to implement the filter interface:

**interface.go**

```
package filter

import (
    "github.com/google/gopacket"
)

/*
  Filter function plugins will need to initialize an object named 'Filter' that implements this interface

  Execute will be invoked for every packet going through the Marconi Net codec,
  and expects the result of the filter application to be written to FilterResponse
*/
type Filter interface {
    Execute(gopacket.Packet, *FilterResponse)
}
```

**vars.go**

```
package filter

/*
  Each filter package will need to declare a var called 'Filter' that implements the Filter interface
*/
const(
    FILTER_INTERFACE_OBJ_NAME = "Filter"
)

// Either accept or drop a packet that is coming through the filter
type Action int
const(
    ACCEPT Action = iota  // 0
    DROP                  // 1
)

/*
  Response that the filter can use to pass information back to the filter manager
*/
type FilterResponse struct {
    Msg     string
    Status  Action
}
```

Here is one example of a filter that secures a network to only allow Bitcoin traffic.


**btc_filter.go**

```
package main

import (
  "github.com/google/gopacket"
  "github.com/google/gopacket/layers"
  "gitlab.neji.vm.tc/marconi/marconid/net/packet/types"
)

type btcFilter int
var Filter btcFilter

// Bitcoind uses port 8333 (UDP and TCP)
func (t btcFilter) Execute(p gopacket.Packet, response *mpacket_types.FilterResponse) {
  // Check if the packet is UDP and is sent to/from port 8333
  if udpLayer := p.Layer(layers.LayerTypeUDP); udpLayer != nil {
    udp, _ := udpLayer.(*layers.UDP)
    if udp.DstPort == 8333 || udp.SrcPort == 8333 {
      response.Status = mpacket_types.ACCEPT
      return
    }
  //Otherwise check if the packet is TCP and is sent to/from port 8333
  } else if tcpLayer := p.Layer(layers.LayerTypeTCP); tcpLayer != nil {
    tcp, _ := tcpLayer.(*layers.TCP)
    if tcp.DstPort == 8333 || tcp.SrcPort == 8333 || tcp.DstPort == 22 || tcp.SrcPort == 22 {
      response.Status = mpacket_types.ACCEPT
      return
    }
  }
  // Drop everything else
  response.Msg = "Dropping non-bitcoin traffic"
  response.Status = mpacket_types.DROP
}
```

# Building a SPC

Smart Packet Contracts are compiled as golang plugins by running the following script: 

```
#!/bin/bash

go get github.com/google/gopacket
go get gitlab.neji.vm.tc/marconi/marconid/net/packet/types
```

Example on how to build the code as a plugin

`go build -v -buildmode=plugin -o btc_neji_filter.so btc_filter.go`


# Deploying a SPC

Smart Packet Contract plugins can be easily deployed by placing them in the `/opt/marconid/bin directory` on any node. They can be enabled and disabled by toggling the `packetFiltersEnabled` flag in `/etc/marconi/marconid/config.yml`
