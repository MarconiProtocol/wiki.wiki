With Marconi, developers have the ability to create decentralized network security and management applications using programmable packets. The following guide demonstrates how a developer can create a smart packet filter which can be deployed across a network.

There's also an [appendix](#appendix) which includes the [Filter Interface Defintion](#interface) and [additional sample code](#sample-code).

## The Challenge

Many people get phished when they inadvertently click on a URL which they think is legitimate. Attackers typically fool their targets by creating URLs with subtle unicode characters that make the URL resemble a legitimate URL. Let's create a simple filter that blocks any URL with unicode characters. Note that this filter is overly simplistic, but it still demonstrates the capabilities of Marconi Filters.

## Step 1 - Write the Filter

Create a new directory for our filter code:

```
$ mkdir ~/filter_src
$ cd ~/filter_src
$ vim unicode_filter.go
```

Enter the following code which will inspect DNS packets to see if the domain name contains a unicode character. Any such packets will be dropped.

```
package main

import (
  "github.com/google/gopacket"
  "github.com/google/gopacket/layers"
  "git.marconi.org/marconiprotocol/sdk/packet/filter"
  "strings"
)

type domainFilter int
var Filter domainFilter

func (t domainFilter) Execute(p gopacket.Packet, response *m_packet_filter.FilterResponse) {
  dnsLayer := p.Layer(layers.LayerTypeDNS)

  // Only inspect DNS packets and ignore everything else
  if dnsLayer != nil {
    dns, _ := dnsLayer.(*layers.DNS)
    // Check for unicode characters in the payload which contains the domain name
    for i := 0; i < len(dns.Questions); i++ {
      s := string(dns.Questions[i].Name)
      if strings.Contains(s, "xn--") {
        response.Msg = "Found DNS question with unicode, DROP: " + s
        response.Status = m_packet_filter.DROP
        return
      }
    }
  }

  response.Msg = "Safe Traffic, ACCEPT"
  response.Status = m_packet_filter.ACCEPT
}
```

The [appendix](#appendix) includes more details on the [Filter Interface Defintion](#interface).

## Step 2 - Docker Setup

Filters are implemented as golang plugins. To avoid package dependency mismatches, there is a [build environment docker image](https://hub.docker.com/r/marconiprotocol/build_env_packet_filter) which has all the pre-requisites required to compile a filter.

First, follow the [official documentation to install docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/).

## Step 3 - Container Setup

When running the docker container we recommend mounting the directory of your filter source files to simplify deployment.

The following assumes that your filter source code lives in `~/filter_src` and will make it available in your container at `/docker_filter_src`

```
$ docker run -it -v ~/filter_src:/docker_filter_src marconiprotocol/build_env_packet_filter /bin/bash
```

## Step 4 - Compilation


In the Docker container go to your mounted filter source directory and build the plugin. The compiled filter has a ".so" extension.

```
$ cd /docker_filter_src
$ go build -v -buildmode=plugin -o unicode_filter.so unicode_filter.go
```

## Step 5 - Deploy
Once your filter has compiled successfully you can exit the container and deploy your filter to `/opt/marconi/bin/filters` so that it can be enabled.


```
$ exit
$ mkdir /opt/marconi/bin/filters
$ cp ~/filter_src/unicode_filter.so /opt/marconi/bin/filters/
```

## Step 5 - Enabling the filter

Follow the [instructions for using a network filter](https://github.com/MarconiProtocol/wiki/wiki/Filters#using-a-marconi-filter) to enable it.

## Step 6 - Verifying the Filter

To validate that the filter is working let's create a two node network where one node (aka **NodePull**) is getting all of it's internet traffic through the other node (aka **NodeProvide**). **NodePull** is the one where the filter is running.

1. Create a Network
    Use the [Setup](https://github.com/MarconiProtocol/wiki/wiki/setup-instructions-Mainnet) and [Network Creation](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network) to create a network using **NodePull**. Then add **NodeProvide** as another node on the network.

    The following steps assume that no other nodes are part of the network.

2. Setup **NodePull** to get all of it's internet traffic through **NodeProvide**
    1. If you're SSH'd into **NodePull** you'll want to ensure that you can maintain that connection even though all remaining traffic is being routed through **NodeProvide**
        1. Determine the public IP address of your local machine (the one that's SSH'd to other machines). If you're behind a router then `ifconfig` won't work for this, you can instead visit a site such as http://ifconfig.pw. Call this ${origin_ip}.
        2. On **NodePull** run `route -n` to determine the default gateway. Call this ${gateway}
        3. On **NodePull** run `sudo route -v add -net ${origin_ip}/32 netmask 255.255.255.255 gw ${gateway}`
    2. On **NodePull**
        1. Run `sudo ip route add 10.27.16.0/24 dev mb42`
        2. Run `sudo route -v add -net 0.0.0.0 netmask 128.0.0.0 gw 10.27.16.11`
        3. Run `sudo route -v add -net 128.0.0.0 netmask 128.0.0.0 gw 10.27.16.11`
        4. Run `echo "nameserver 8.8.8.8" | sudo tee -a /etc/resolv.conf`
    3. On **NodeProvide**
        1. Run `ifconfig` to determine the interface providing internet access. Call this ${net_int}
        2. Run `sudo iptables -v -I FORWARD -i mb42 -o ${net_int} -j ACCEPT`
        3. Run `sudo iptables -v -t nat -I POSTROUTING -o ${net_int} -j MASQUERADE`
        4. Run `sudo sysctl -w net.ipv4.ip_forward=1`
3. Test unicode and non-unicode domains
    1. On **NodePull** run `curl google.com` and observe that the webpage is returned
    2. On **NodePull** run `curl https://i❤.ws/` and observe that the webpage is NOT returned because the DNS packet is dropped by the Marconi Filter




# APPENDIX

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

#### ICMP Filter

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

#### Bitcoin Traffic Filter

The following filter secures a blockchain network by blocking all non-Bitcoin traffic.

The bitcoin protocol uses TCP port 8333 by default for communication between nodes on the mainnet.
Thus creating a filter to allow only packets using the Transmission Control Protocol (TCP) with source or destination port 8333 will ensure only bitcoin traffic is allowed to your node.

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
