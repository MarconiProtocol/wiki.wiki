## Create A Network

With Marconi it's simple to create a flat network across your nodes without requiring any additional bridges, routers or switches. 

## Step 0 - Procure Machines

To start you'll need a few nodes to connect. Each of these should be running Ubuntu 16.04; Cent OS 7 support will be coming in the near future. If you don't have any local machines that you'd like to connect, you can always provision machines via your favorite cloud provider. The following have been tested with Marconi:

* [OVH](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#ovh)
* [Vultr](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#vultr)
* [DigitalOcean](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#digitalocean)
* [AWS](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#aws)
* [AWS Lightsail](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#aws-lightsail)
* [Google Compute Engine](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#google-compute-engine)
* [Azure](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#azure)
* [Kubernetes](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#kubernetes)


## Step 1 - Setup Marconi
For this guide let's assume you have **Node A**, **Node B** and **Node C** and wish to connect them using Marconi.

Run through the **[setup instructions](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions)** on each node. (You'll only need Marcos on **Node A** which we will use to manage the network.)

Make note of the NodeID for each node since you'll be referencing that later.

## Step 2 - Create A Network (Node A)

On **Node A**: 

Get the account address
```
# mcli -console
$ $ credential
$ account list
```

This will display a list of all the available accounts.

Unlock that account and then create a network. _The account will automatically re-lock after thirty minutes._

```
$ account unlock <0x_ACCOUNT_ADDRESS>
$ $ net
$ create use
```
_Creating a network requires a block confirmation and can sometimes take over a minute._

This will output a network address. Make note of it since **Node B** and **Node C** will need to join this network later.

## Step 3 - Add Nodes To The Network (Node A)

On **Node A**:

Use the NodeID's to create a relationship between all nodes in the network. _Reminder: NodeID's always start with "Nx"._

```
$ peer add_relation <Nx_NODEID_A> <Nx_NODEID_B>
$ peer add_relation <Nx_NODEID_B> <Nx_NODEID_C>
$ peer add_relation <Nx_NODEID_C> <Nx_NODEID_A>
```

## Step 4 - Join Network (Node A, Node B & Node C)

On **Node A**, **Node B** and **Node C**:

Join the new network using the network address from Step 2 

```
# mcli -console
$ $ net
$ join <0x_NETWORK_ADDRESS>
```

Launch all Marconi components on **Node A**, **Node B** and **Node C** if they aren't already running from before.

```
# mcli -console
$ $ process
$ run_gmeth
$ run_middleware
$ run_marconid
```

It can take up to a minute or two for all of the mPipes to be established across the nodes.

## Step 5 - Verify Connection

Without any additional hardware the Marconi Protocol created a flat network where each node peers with other nodes regardless of geographic location, cloud provider or underlying hardware (dedicated/cloud/container). Each node has a private IP and can talk to other nodes as if they were sitting next to each other in a data center. Many networking features that are typically blocked by the firewall rules used to secure a node (e.g. ICMP/ping) can run unimpeded on a Marconi Network. See the ping example below:

### Ping
In a _separate SSH session_ connect to **Node A** and check for the internal Marconi IP

`# ifconfig`

Look for the interface named "mb42" and note the IP address. Marconi nodes use the `10.27.16.XXX` IP address range. If you see a `10.42.0.XXX` address please wait a little longer as this is just used for startup.

In a _separate SSH session_ connect to **Node B** and ping internal Marconi IP for **Node A**

`# ping <IP address>`

You can repeat this process with **Node C**.

### Performance Testing with iperf3
If you want to go one step further, one tool that we use internally to evaluate network connections is iperf3. With this simple utility you can see performance metrics when sending both TCP and UDP traffic.

In a _separate SSH session_ from where mcli is running on each node

1. Install iperf on **Node A** and **Node B**
    ```
    # sudo apt-get update
    # sudo apt install iperf3
    ```

2. On **Node A** set it as the iperf3 server

    `# iperf3 -s`

3. On **Node B** send traffic to **Node A** using iperf3

    For testing TCP traffic run

    `# iperf3 -c <NODE_A_MARCONI_IP>`

    For testing UDP traffic run

    `# iperf3 -c <NODE_A_MARCONI_IP> -u`

    When testing UDP traffic it's sometimes helpful to disable bandwidth limits

    `# iperf3 -c <NODE_A_MARCONI_IP> -u -b 0`

## Step 6 - Background Mode
For day to day use of the network it's not always practical to maintain open console sessions on each node. Now that the network is configured all of the Marconi components can be run in background mode. [Learn more about running in background mode](https://github.com/MarconiProtocol/wiki/wiki/Background-Mode).
