You can use the following steps to setup Marconi on a machine you'd like to connect to a Marconi Network. The machine should be running Ubuntu 16.04; Cent OS 7 support will be coming in the near future. If you don't have machines that you'd like to connect or if you want some additional test machines the following hosting providers have been tested with Marconi:

* [OVH](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#ovh)
* [Vultr](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#vultr)
* [DigitalOcean](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#digitalocean)
* [AWS](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#aws)
* [AWS Lightsail](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#aws-lightsail)
* [Google Compute Engine](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#google-compute-engine)
* [Azure](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#azure)
* [Kubernetes](https://github.com/MarconiProtocol/wiki/wiki/Creating-Cloud-Instances#kubernetes)

## Step 1 - Install Software

Create the directories for the Marconi components. 

_We recommend using a non-root user for the following steps. However, if you choose to use the "root" user you'll need to make sure you're always using "root" (or `sudo` with a non-"root" user) for the entire setup process AND every time you run `mcli`._


```console
# sudo mkdir -p /opt/marconi && sudo chown $USER.$USER /opt/marconi
```

Downloaded the binaries and untar them. (The URL is also available on the [releases page](https://github.com/MarconiProtocol/wiki/wiki/Releases).)

```console
# cd /opt/marconi && curl -L https://marconi.download | tar -xz
```

Run mcli in download mode to get all of the required components. 

```console
# export PATH=$PATH:/opt/marconi/bin
# mcli --mode=download
```

Configure the setuid bit. See [here](https://github.com/MarconiProtocol/wiki/wiki/FAQ#why-is-marconid-using-higher-privilege) for more information on why this is needed.

```console
# sudo chown root.root bin/marconid_linux_amd64
# sudo chmod 4755 bin/marconid_linux_amd64 
```

## Step 2 - Create Account & Node ID

Launch mcli and create your first account

```
# mcli -console
$ gmeth
$ account create
```
This will display your account address. Make a note of this as it will be needed for tasks like creating a network.

**_WARNING: Remember the password used to create your account since it cannot be recovered if forgotten._**

Generate a set of public and private keys for a node.

```
$ key generate_mpkey <0x_ACCOUNT_ADDRESS>
```

This will output the **pubKeyHash** for the public key. Note that pubKeyHashes always start with "Px" to help differentiate them from account addresses and network addresses. Make note of this as it will be used for tasks like adding a node to a network. 

Use the newly generated keys. You'll need to pass your _account address_ for this step.

```
$ key use_mpkey <0x_ACCOUNT_ADDRESS>
```
Type `mpkey0` to select the first **pubKeyHash**.


Exit mcli

```
$ exit
```

## Step 3 - Run Components With New Account

Re-launch mcli and start the Marconi components using the new account and node identifier. Note that `run_middleware` can take up to 15 seconds to run.

```
# mcli -console
$ process
$ run_gmeth
$ run_middleware
$ run_marconid
```

## Step 4 - Fund Account
Network management actions will require Marconi tokens (marcos) to complete. If you're using the testnet [go here to request marcos](https://github.com/MarconiProtocol/wiki/wiki/Account-Management#fund-account).

Once you have tokens you can now perform network actions like [creating a network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network).

