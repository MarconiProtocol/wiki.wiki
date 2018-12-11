The following is a reference guide for all of the commands to manage a network. There is also a walk through to [create your own network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network).


## generate_mpkey

`Usage: generate_mpkey <0xYOUR_ADDRESS>`

Example
```
$ ./mcli -console
$ meth
$ key generate_mpkey 0x62cB8831CD8ed1b96020FD39bf9adDEB9c012C07
```

This will output the pub key hash for a new set of keys can be used to identify a node on the network. Note that the mpkeys must be exported via export_mpkey before they can be used.


## export_mpkey

`Usage: export_mpkey <0xYOUR_ADDRESS>`

Example
```
$ ./mcli -console
$ meth
$ key export_mpkey 0x62cB8831CD8ed1b96020FD39bf9adDEB9c012C07
```

This will export all mpkeys associated with this account to accounts/GMrc_Account_key-<pub key hash>_mpkeys/

## Create A Network

`Usage: network create`

Example
```
$ ./mcli -console
$ mnet
$ network create
```
This will output the network contract address for the newly created network. 

## Add Network Peers

`Usage: add_peer <0xNETWORK_CONTRACT_ADDRESS>  <PEER_PUB_KEY_HASH>`

Example
```
$ ./mcli -console
$ mnet
$ add_peer <0xNETWORK_CONTRACT_ADDRESS>  <PEER_PUB_KEY_HASH>
```

This will add another node to the network as a peer. Note that this new node will not establish an mPipe with any other nodes unless a peer relation is added via <add_peer_relation>.

## Add Peer Relation

`Usage: add_peer_relation <0xNETWORK_CONTRACT_ADDRESS>  <PEER_PUB_KEY_HASH>  <OTHER_PEER_PUB_KEY_HASH>`

Example
```
$ ./mcli -console
$ mnet
$ add_peer_relation <0xNETWORK_CONTRACT_ADDRESS>  <PEER_PUB_KEY_HASH>
```

This will establish an mPipe between two nodes in the network. 

## Get Peer Relations

`Usage: peers get_relations <PUB_KEY_HASH>`

```
$ ./mcli -console
$ mnet
$ peers get_relations <PUB_KEY_HASH>
```

This will output info for peers connected to the specified node

# Get Peer Info

`Usage: peers get_peer_info <PUB_KEY_HASH>`

Example
```
$ ./mcli -console
$ mnet
$ peers get_peer_info <PUB_KEY_HASH>
```

This will output info for the specified node

## Remove Peer

`Usage: peers remove <0xPEER_PUB_KEY_HASH>`

Example
```
$ ./mcli -console
$ mnet
$ network use 0x<NETWORK_CONTRACT_ADDRESS>
$ peers remove <0xPEER_PUB_KEY_HASH>
```

Removes a peer from a network. Note the network needs to be specified first using the "network use" command

# Delete Network

`Usage: network delete`

Example
```
$ .mcli -console
$ mnet 
$ network use 0x<NETWORK_CONTRACT_ADDRESS>
$ network delete
```

Deletes a network. Note that the network needs to be specified first using the "network use" command
