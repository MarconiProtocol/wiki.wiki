## Create A Network

With Marconi it's simple to create a flat network across your nodes without requiring any additional bridges, routers or switches. 

## Step 0 - Procure Machines

To start you'll need a few nodes to connect. Each of these should be running Ubuntu 16.04. (Cent OS 7 support will be coming in the near future). If you don't have any local machines that you'd like to connect, you can always provision machines via your favorite cloud provider. AWS and OVH have both been fully tested with Marconi.

### Creating OVH Instances
We recommend using OVH as it is a cheaper alternative to AWS, but still offers a lot of functionality that works well with Marconi. If you want to experiment with a network where each node has a publicly facing external IP then you'll also want to use OVH.

To setup an OVH instance just follow these steps:
FILL ME IN


### Creating AWS Instances
Many people like using AWS because of the extensive suite of products & services that are offered or because they are already setup with AWS. Marconi also works great with AWS, but only with internal Amazon IP addresses. Marconi support for external facing public IPs will be coming shortly.

To setup an AWS instance just follow these steps:
FILL ME IN



## Step 1 - Setup Marconi
For this guide let's assume you have **Node A**, **Node B** and **Node C** and wish to connect them using Marconi.

Run through the **[setup instructions](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions)** on each node. (You'll only need Marcos on **Node A** which we will use to manage the network.)

Make note of the pubKeyHash for each node since you'll be referencing that later.

## Step 2 - Create A Network

On Node A get the account address
```
$ sudo ./mcli -console
$ meth
$ account list
```

This will display a list of all the available accounts.

Unlock that account and then create a network. _The account will automatically re-lock after five minutes._

```
$ account unlock <ACCOUNT ADDRESS>
$ root
$ mnet
$ network create
```
_Creating a network requires a block confirmation and can sometimes take over a minute._

This will output a network address. Make note of it since **Node B** and **Node C** will need to join this network later.

Activate that network for this node

```
$ network use <NETWORK CONTRACT ADDRESS>
```


## Step 3 - Add Nodes To The Network

On **Node A** add the pubKeyHash's that were created on each node in Step 1

```
$ peers add <pubKeyHash from node A>
$ peers add <pubKeyHash from node B>
$ peers add <pubKeyHash from node C>
```

Create an mPipe between any two nodes that you want to communicate

```
$ peers add_relation <pubKeyHash from node A> <pubKeyHash from node B>
$ peers add_relation <pubKeyHash from node B> <pubKeyHash from node C>
$ peers add_relation <pubKeyHash from node C> <pubKeyHash from node A>
```

## Step 4 - Join Network

On **Node A**, **Node B** and **Node C** join the new network using the network address from Step 2 

```
$ sudo ./mcli -console
$ mnet
$ network join <network address>
```

On **Node A**, **Node B** and **Node C** and relaunch all of the components

```
$ exit
$ sudo ./mcli -console
$ process
$ run_meth
$ run_middleware
$ run_marconid
```

## Step 5 - Verify Connection

In a _separate SSH session_ connect to **Node A** and check for the internal Marconi IP

`$ ifconfig`

Look for the interface named `mb##` (where ## can be any two digits) and note the IP address.

In a _separate SSH session_ connect to **Node B** and ping internal Marconi IP for **Node A**

`$ ping <IP address>`

You can repeat this process with **Node C**
