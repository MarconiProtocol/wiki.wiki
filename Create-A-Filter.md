With Marconi, developers have the ability to create decentralized network security and management applications using smart packet contracts. The following guide demonstrates how a developer an create a smart packet filter which can be deployed across a network.

## The Challenge

Many people get phished when they inadvertantly click on a URL which they think is legitimate. Attackers typically create URLs with subtle unicode characters to fool their targets. Let's create a simple filter that blocks any URL with unicode characters. Note that this filter is overly simplistic and will have false positives, but it still demonstrates the capabilites of Marconi Filters.

## Step 1 - Write the Filter

Let's create a new directory for our filter code:

```
# mkdir /filter_src
# cd /filter_src
# vim unicode_filter.go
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

## Step 2 - Docker Setup

Filters are implemented as a golang plugin. In order to avoid package dependency mismatches, we have prepared a build environment as a docker image (`marconiprotocol/build_env_packet_filter`) which has all the pre-requisites required to compile your own filter. 

Follow the [official instructions for installing Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/).

## Step 3 - Container Setup

We recommend mounting the directory of your filter source files when running the docker container

The following assumes that your filter source code lives in `/filter_src` and will make it available in your container at `docker_filter_src`

```
$ docker run -it -v /filter_src:/docker_filter_src marconiprotocol/build_env_packet_filter /bin/bash
```

## Step 4 - Compilation


In the Docker container find your mounted location and build the plugin. 

```
# cd /docker_filter_src
# go build -v -buildmode=plugin -o unicode_filter.so unicode_filter.go
```

## Step 5 - Deploy
Once your filter has compiled successfully you can exit the container and deploy your filter to `/opt/marconi/bin/filters` so that it can be enabled.


```
# exit
# mkdir /opt/marconi/bin/filters
# cp /local_filter_src/unicode_filter.so /opt/marconi/bin/filters/
```

## Step 5 - Enabling the filter

Follow the [instructions for using a network filter](https://github.com/MarconiProtocol/wiki/wiki/Filters#using-network-filters) to enable it. 

## Step 6 - Verifying the Filter

To validate that the filter is working let's create a two node network where one node (aka **NodePull**) is getting all of it's internet traffic from the other node (aka **NodeProvide**). **NodePull** is the one where the filter is running.

    1. Use the [Setup](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions) and [Network Creation](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network) to create a network using **NodePull**. Add **NodeProvide** as another node on the network.

    2. Setting up **NodePull** to get all of it's internet traffic from **NodeProvide** takes a few steps
        1. If you're SSH'd into **NodePull** you'll want to ensure that you can maintain that connection even though all remaining traffic is being routed through **NodeProvide**
            1. On the machine that's connected to **NodePull** use `ifconfig` to determine its IP address. Call this ${origin_ip}.
            2. On **NodePull** run `route -n` to determine the default gateway. Call this ${gateway}
            3. On **NodePull** run `sudo route -v add -net ${origin_ip}/32 netmask 255.255.255.255 gw ${gateway}`
        2. On **NodePull**
            1. Run `sudo ip route add 10.27.16.10/24 dev mb42`
            2. Run `sudo route -v add -net 0.0.0.0 netmask 128.0.0.0 gw ${NODE_IP}`
            3. Run `sudo route -v add -net 128.0.0.0 netmask 128.0.0.0 gw ${NODE_IP}`
            4. Run `echo "nameserver 8.8.8.8" | sudo tee -a /etc/resolv.conf`
        3. On **NodeProvide**
            1. Run `ifconfig` to determine the interface providing internet access. Call this ${net_int} 
            2. Run `sudo iptables -v -I FORWARD -i mb42 -o ${net_int} -j ACCEPT`
            3. Run `sudo iptables -v -t nat -I POSTROUTING -o ${net_int} -j MASQUERADE`
            4. Run `sudo sysctl -w net.ipv4.ip_forward=1`
    3. Testing Unicode and non-unicode domains
        1. On **NodePull** run `curl google.com` and observe that the webpage is returned
        2. On **NodePull** run `curl https://i❤.ws/` and observe that the webpage is NOT returned becuase the DNS packet is dropped by the Marconi Filter
