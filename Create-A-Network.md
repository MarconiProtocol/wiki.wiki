## Create A Network

With Marconi it's simple to create a flat network across your nodes without requiring any additional bridges, routers or switches. 

## Step X - Procuring Machines

To start you'll need a few nodes to connect. Each of these should be running Cent OS 7 or Ubuntu 16. (Debian 9 support will be coming in the near future). If you don't have any local machines that you'd like to connect, you can always provision machines via your favorite cloud provider. AWS and OVH have both been fully tested with Marconi.

**Creating OVH Instances**
We recommend using OVH as it is a cheaper alternative to AWS, but still offers a lot of functionality that works well with Marconi. If you want to experiment with a network where each node has a publicly facing external IP then you'll also want to use OVH.

To setup an OVH instance just follow these steps:
FILL ME IN


**Creating AWS Instances**
Many people like using AWS because of the extensive suite of products & services that are offered or because they are already setup with AWS. Marconi also works great with AWS, but only with internal Amazon IP addresses. Marconi support for external facing public IPs will be coming shortly.

To setup an AWS instance just follow these steps:
FILL ME IN

For this guide let's assume you've created three nodes with the following IP addresses:

Node A - 54.144.214.201
Node B - 54.144.214.202
Node C - 54.144.214.203

## Step 1 - Setup Marconi
On each machine you'll first need to <download> the latest Marconi binaries. 

One Node A go through the full <setup instructions>.

On Node's B & C, since they're all part of the same network, it's only necessary to go through Step 1 of the <setup instruction> and part of Step 2. On Node's B & C it's not necessary to create a new account. If you opt to use the same account that was created on Node A you can simply update the UserAddress key in Node B & C's meth_config.json file.

## Step 2 - Generate Key Pairs

On one machine use the cmli to create a set of public and private keys for each machine that will be a part of the network. Since we have two nodes we'll need two sets of keys.

```
$ ./mcli -console
$ meth
$ key
$ generate_mpkey <your pub key hash>
```

Note the pub key hashes that are generated each time

## Step X - Export Key Pairs

`$ export_mpkey <your pub key hash>`

This will export all mpkeys associated with this account to accounts/GMrc_Account_key-<pub key hash>_mpkeys/

## Step X - Create the Network

Go back to the main menu and then create a network

```
$ root
$ mnet
$ network create
```

Note the network contract address that's output by "network create". 

Add the pub key hash for each key pair generated previously

`$ add_peer <0xNETWORK_CONTRACT_ADDRESS>  <PEER_PUB_KEY_HASH>`

Create an mPipe between the nodes in your network

`$ add_peer_relation <0xNETWORK_CONTRACT_ADDRESS>  <PEER_PUB_KEY_HASH>  <OTHER_PEER_PUB_KEY_HASH>`


## Step X - Setup Local key Pair

Exit from the mcli and then setup a local key pair for use. It doesn't matter which key goes to which node as long as no two nodes share the same set of keys.

```
$ exit
$ mv accounts/GMrc_Account_key-<pub key hash>_mpkeys/mpkey<keyID>* etc/marconid/keys
```

Rename the keys:

```
$ mv mpkey<key id> mpkey
$ mv mpkey<key id>.pub mpkey.pub
```

Start marconid so that it starts using the new key pair

```
$ cd /opt/marconid/
$ ./mcli
```

## Step X - Setup Remote Key Pair

You'll need to securely transfer one pair of keys to each node in the network. There are multiple ways to do this and we'll use scp here.

`$ scp accounts/GMrc_Account_key-<pub key hash>_mpkeys/mpkey<id>* <username>@<IP address for other node>:/opt/marconid/etc/marconid/keys`

On the target machine rename the keys:

```
$ cd /opt/marconid/etc/marconid/keys/
$ mv mpkey<key id> mpkey
$ mv mpkey<key id>.pub mpkey.pub
```

Start marconid so that it starts using the new key pair

```
$ cd /opt/marconid/
$ ./mcli
```

## Step X - Verify Connection

Each machine now has an internal Marconi IP

$ ifconfig

Look for the mtap interface where the IP address starts with X.X.X.X

