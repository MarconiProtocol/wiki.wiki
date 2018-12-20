# Other Helpful Commands
The following is a reference guide for all of the commands to manage a network. There is also a walk through to [create your own network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network).

# Managing Network Nodes

## Generate Node Keys

`Usage: generate_mpkey <0x_ACCOUNT_ADDRESS>`

Create a new set of keys to identify a node on the network and output the pubKeyHash (hash of the public key).

_Example:_
```
# mcli -console
$ gmeth
$ key generate_mpkey 0x62cB8831CD8ed1b96020FD39bf9adDEB9c012C07
```


## Use Node Keys

`Usage: use_mpkey <0x_ACCOUNT_ADDRESS>`

Bring up a selector where you can choose which set of node keys to use for the current machine.

_Example:_
```
# mcli -console
$ gmeth
$ key use_mpkey 0x3c5358ebE9c7751fBaedDa74DB47199B3E0D0318
Here are the list of keys belonging to the account:
MPKeys:
mpkey0         24c734a2918896697eb3b619ffb1ef18b0c5b5e0
mpkey1         1a77dbc3804c97ed29271856d7e73554fa1835bf

Which key do you wish to use?
mpkey0
Please enter your account password: 
****
Successfully exported the mpkey: mpkey0 to ./etc/marconid/keys
```

## List Node Keys

`Usage: key list <0x_ACCOUNT_ADDRESS>`

Display all of the node keys associated with an account.

_Example:_
```
# mcli -console
$ gmeth
$ gmeth $ key list_mpkey_hashes 0x3c5358ebE9c7751fBaedDa74DB47199B3E0D0318
MPKeys:
mpkey0         24c734a2918896697eb3b619ffb1ef18b0c5b5e0
mpkey1         1a77dbc3804c97ed29271856d7e73554fa1835bf
```

## Export Node Keys

`Usage: export_mpkey <0x_ACCOUNT_ADDRESS>`

Export all mpkeys associated with this account to accounts/GMrc_Account_key-<pub key hash>_mpkeys/

_Example:_
```
# mcli -console
$ gmeth
$ key export_mpkey 0x62cB8831CD8ed1b96020FD39bf9adDEB9c012C07
```

# Managing a Network

## Create A Network

`Usage: network create`

Create a network and output the network contract address. This action requires marcos and a block confirmation to complete. As such, it can take over a minute to complete in some cases.

_Example:_
```
# mcli -console
$ mnet
$ network create
```

## Use A Network

`Usage: network use <0x_NETWORK_CONTRACT_ADDRESS>`

Specify a network for use with future network commands like `peers add` and `peers add_relation`

_Example:_
```
# mcli -console
$ mnet
$ network use 0xa660fF4B0be3669B926a2FC160C114CE7a5C4664
Using network contract:
0xa660fF4B0be3669B926a2FC160C114CE7a5C4664
```

## Join A Network

`Usage: network join <0x_NETWORK_CONTRACT_ADDRESS>`

Join the specified network. 

_Example:_
```
# mcli -console
$ mnet
$ network join 0xa660fF4B0be3669B926a2FC160C114CE7a5C4664
Successfully updated networkContractAddress in config.yml 0xa660fF4B0be3669B926a2FC160C114CE7a5C4664
```

## Add Network Peers

`Usage: add_peer <0x_NETWORK_CONTRACT_ADDRESS>  <Px_PUB_KEY_HASH>`

Add a node to the network. Note a peer relation must be added via <add_peer_relation> to create an mPipe between the nodes.

_Example:_
```
# mcli -console
$ mnet
$ add_peer <0x_NETWORK_CONTRACT_ADDRESS>  <Px_PUB_KEY_HASH>
```

## Add Peer Relation

`Usage: add_peer_relation <0x_NETWORK_CONTRACT_ADDRESS>  <Px_PUB_KEY_HASH>  <Px_PUB_KEY_HASH>`

Create an mPipe between two nodes in the network. 

_Example:_
```
# mcli -console
$ mnet
$ add_peer_relation <0x_NETWORK_CONTRACT_ADDRESS>  <Px_PUB_KEY_HASH>
```

## Get Peer Relations

`Usage: peers get_relations <Px_PUB_KEY_HASH>`

Output info for peers connected to the specified node

_Example:_
```
# mcli -console
$ mnet
$ peers get_relations <Px_PUB_KEY_HASH>
```

## Get Peer Info

`Usage: peers get_peer_info <Px_PUB_KEY_HASH>`

Display info for the specified node

_Example:_
```
# mcli -console
$ mnet
$ peers get_peer_info <Px_PUB_KEY_HASH>
```

## Remove Peer

`Usage: peers remove <0x_PUB_KEY_HASH>`

Removes a peer from a network. Note the network needs to be specified first using the "network use" command

_Example:_
```
# mcli -console
$ mnet
$ network use <0x_NETWORK_CONTRACT_ADDRESS>
$ peers remove <0x_PUB_KEY_HASH>
```

## Delete Network

`Usage: network delete <0x_NETWORK_CONTRACT_ADDRESS>`

Deletes a network. Note that the network needs to be specified first using the "network use" command

_Example:_
```
# mcli -console
$ mnet 
$ network delete 0xa660fF4B0be3669B926a2FC160C114CE7a5C4664
```


## Get Network Info

`Usage: network get_network_info`

Display network info including which peers are in the network and the account address that administers the network.

_Example:_
```
# mcli -console
$ mnet 
$ get_network_info 0xa660fF4B0be3669B926a2FC160C114CE7a5C4664
Peer Info:
Network Id                                                              7
Network Admin                  0x3c5358ebE9c7751fBaedDa74DB47199B3E0D0318
Peers in the network:
0                                24c734a2918896697eb3b619ffb1ef18b0c5b5e0
1                                e44ea866f44181a29825e622832bd1548da4c0c4
```

