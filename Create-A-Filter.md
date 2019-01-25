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

Enter the following code which will inspect DNS packets to see if the payload contains a URL with unicode characters in it. Any packets with these unicode URLs will be dropped.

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
