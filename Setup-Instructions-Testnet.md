You can use the following steps to setup Marconi on a machine you'd like to connect to the Marconi **Testnet**.

If you'd like you explore the Marconi **Mainnet** [please refer to these instructions](https://github.com/MarconiProtocol/temp-wiki/wiki/Setup-Instructions-Mainnet).

## Minimum Requirements

**Operating System**

* Ubuntu 16.04
* Ubuntu 18.04 and Cent OS 7 support coming soon

**Memory**
* 2GB of memory
* It's possible to run Marconi with 1GB of memory, but a swapfile will be needed. Follow [this guide](https://support.rackspace.com/how-to/create-a-linux-swap-file/) to create a swapfile.

**Procuring Machines**

If you don't have machines that you'd like to connect or if you want some additional test machines the following hosting providers have been tested with Marconi:

* [AWS](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#aws)
* [AWS Lightsail](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#aws-lightsail)
* [Azure](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#azure)
* [DigitalOcean](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#digitalocean)
* [Google Compute Engine](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#google-compute-engine)
* [OVH](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#ovh)
* [Vultr](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#vultr)
* [Alicloud](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#alicloud)

## Step 1 - Install Software

Create the directories for the Marconi components.

_We recommend using a non-root user for the following steps. However, if you choose to use the "root" user you'll need to make sure you're always using "root" (or `sudo` with a non-"root" user) for the entire setup process AND every time you run `mcli`._


```console
$ sudo mkdir -p /opt/marconi && sudo chown $USER:$USER /opt/marconi
```

Downloaded the binaries and untar them. The specific download link for each Testnet and for your specific platform is available on the releases wiki for [Testnet-1](https://github.com/MarconiProtocol/wiki/wiki/Releases-Testnet-1) and [Testnet-2](https://github.com/MarconiProtocol/wiki/wiki/Releases-Testnet-2).

```console
$ cd /opt/marconi && curl -L https://marconi.download/testnet1/0.1.0/marconi-mcli-testnet1-v0.1.0-ubuntu.16.04.tar.gz | tar -xz
```

Run mcli in download mode to get all of the required components.

```console
$ export PATH=$PATH:/opt/marconi/bin
$ mcli --mode=download
```

Configure the setuid bit. See [here](https://github.com/MarconiProtocol/wiki/wiki/FAQ#why-is-marconid-using-higher-privilege) for more information on why this is needed.

```console
$ sudo chown root:root bin/marconid_linux_amd64
$ sudo chmod 4755 bin/marconid_linux_amd64
```

## Step 2 - Create Account & Node ID

Launch mcli

```
$ mcli -console
```

You're now in the `home` mode and will need to jump to the `credential` mode to create an account. [Learn more about command line modes](https://github.com/MarconiProtocol/wiki/wiki/Command-Line-Modes).

```
> j credential
> account create
```
This will display your account address. Make a note of this as it will be needed for tasks like creating a network.

**_WARNING: Remember the password used to create your account since it cannot be recovered if forgotten. It's good practice to [create a backup](https://github.com/MarconiProtocol/wiki/wiki/Account-Backup-and-Restore) if this isn't a test account._**

Generate a set of public and private keys for a node.

```
> key generate <0x_ACCOUNT_ADDRESS>
```

This will also output the **nodeID**. Note that NodeId's always start with "Nx" to help differentiate them from account addresses and network addresses. Make note of this as it will be used for tasks like adding a node to a network.

## Step 3 - Run Components

Jump to the `process` mode to start all of the required components.

```
> j process
```

Start the Marconi components using the new account and nodeID. Note that `run middleware` can take up to 15 seconds to run.

```
> run gmeth
> run middleware
> run marconid
```

## Step 4 - Fund Account
Network management actions will require Marconi tokens (marcos) to complete. If you're using the testnet [go here to request marcos](https://github.com/MarconiProtocol/wiki/wiki/Credential-Management#fund-account).

Once you have tokens you can now perform network actions like [creating a network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network).
