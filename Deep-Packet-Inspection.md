In this filter example, the information needed to construct a signature which can be used for identifying which packets to filter is only available as bytes and will require some work inspect.

### TLS 1.3 Version Filter
`gopacket` provides a way to access the most common data in a packet, but for anything else, the developer will need to write code to inspect the data payload. The data payload is byte data, and is how data structures / objects are represented when they need to be transmitted or stored. The process of transforming objects into byte data and back is called `marshalling` and `unmarshalling`.

Before starting, the developer will need to learn more about the byte data format of the payload to be inspected. A tool that is commonly used to inspect packets is wireshark. It can be installed through the command: `apt-get install wireshark` or built from [source](https://www.wireshark.org/#download). 

This doc will not cover the entirety of unmarshalling TLS packets, but is more of an example on how you could go about inspecting and filtering packets with any type of application or payload data.  

![](https://s3.us-east-2.amazonaws.com/marconi-files/github-assets/filters_wireshark.png)  
*Captured packets in wireshark, also shows packet byte data in hex format.*  

To inspect TLS packets the filter should check for TCP packets, in addition we are looking for a packet with payload
```
func (t tlsFilter) Execute(p gopacket.Packet, response *m_packet_filter.FilterResponse) {
    // Check the packet for TCP information
    if tcpLayer := p.Layer(layers.LayerTypeTCP); tcpLayer != nil {
    tcp, _ := tcpLayer.(*layers.TCP)
    // Check TCP payload size, only check if there is data
    if len(tcp.LayerPayload()) > 0 {
      ...
    }t
}
```

The payload is a byte slice that contains the data that may help us determine the version of the TLS packet received. For this example, we are interested in detecting the handshake of [1.2](https://tools.ietf.org/html/rfc5246#section-7.4) and [1.3](https://tools.ietf.org/html/rfc8446#section-4). Another good resource is [this](https://tls13.ulfheim.net/) visual guide.

```
    isTlsPacket, packet := tls_filter.IsTLSPacket(tcp.LayerPayload())
```
`tls_filter.IsTLSPacket` is a function that returns a boolean indicating a TLS packet was found and `packet` is a struct representing the packet data.
The basic TLS information used to initialize `TLSInfo` struct is retreived by reading the byte data into different variables. This process of interpretting byte array into a data object is what we described as unmarshalling.
```
func IsTLSPacket(payload []byte) (bool, interface{}) {
    ...
    sslRecord := uint8(payload[0])
        if sslRecord != CHANGE_CIPHER_SPEC && sslRecord != ALERT && sslRecord != HANDSHAKE && sslRecord != APPLICATION_DATA {
        return false, nil
    }
    tlsVersion := uint16(payload[1])<<8 | uint16(payload[2])
    if tlsVersion != SSL3_VERSION && tlsVersion != TLS1_VERSION && tlsVersion != TLS2_VERSION && tlsVersion != TLS3_VERSION {
        return false, nil
    }
    messageLen := uint16(payload[3])<<8 | uint16(payload[4])
    if messageLen > MAX_LENGTH {
        return false, nil
    }
    tlsInfo := TLSInfo{ sslRecord, tlsVersion, messageLen }
    ...
    // more unmarshalling code below
}
```

This is the payload highlighted in wireshark. 

![](https://s3.us-east-2.amazonaws.com/marconi-files/github-assets/filters_tls13.png)  

*TLS packet inspected*  

The first byte is `0x16` signifying that the TLS packet is a handshake packet.  
The second and third bytes are `0x0303`, which represents either TLS 1.2 OR TLS 1.3.   
The fourth and fifth bytes are `0x0080`, which tells us the length of the remainder of the payload is 128 bytes long.

There are different strategies to differentiate between TLS 1.2 and 1.3.  
TLS 1.3 ServerHello packets include a `supported_versions` extension that can identify that packet as belonging to a TLS 1.3 session. The cipher suite used by the server can also provide information about the version. 


