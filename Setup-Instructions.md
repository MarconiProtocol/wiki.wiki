## Step 1 - Prep Your System

Prep your system

```
$ sudo mkdir /opt/marconid
$ cd /opt/marconid
$ sudo chown $USER /opt/marconid
$ sudo chgrp $USER /opt/marconid
```

Downloaded the [latest release](https://github.com/MarconiProtocol/wiki/wiki/Releases).

`$ wget <binary_url_from_releases_page>`

Untar the tar ball

`$ tar -zxvf mcli.tar.gz`

Download all of the required components. You'll be presented with several end user licenses that you can agree or disagree with at the risk of the software not working properly.

`$ ./mcli --mode=download`

Initialize the genesis block

`$ meth/geth --datadir /opt/marconid/etc/meth/datadir init meth/genesis.json`

## Step 2 - Create Account & Key Pairs

Launch mcli and create your first account

```
$ ./mcli -console
$ meth
meth $ account create
```

It's important to not forget the password used to create your account as this cannot be recovered. Note the pub key hash as it is your unique identifier and will be referenced later.

Export the keystore file.

`meth $ key export_gmrckey 0x51Cf1a31fD3A81412F16562067Cf6FB64DfB3B90 etc/meth/datadir`

Generate a key pair for the account

```
$ key generate_mpkey 0x51Cf1a31fD3A81412F16562067Cf6FB64DfB3B90
```


## Step 3 - Update Config Files

Exit mcli and update the meth_conf.json file to replace the "UserAddress" value with your pub key hash from "account create"

```
$ exit
$ vim marconi_middleware/config/meth_conf.json
```

```
{
  "UserAddress": "**0x51Cf1a31fD3A81412F16562067Cf6FB64DfB3B90**",
  "NetworkManagerSCAddress": "0xd6dc547679ed7090f3651088aff7917914b7ec72",
  "RPC_Host": "http://localhost",
  "RPC_Port": 10004,
  "DataDir": "",
  "DefaultGas": 3000000
}
```

Copy the exported key pair into the keys directory so it can be used by this node

```
$ cp /opt/marconid/accounts/GMrc_Account_Key-51cf1a31fd3a81412f16562067cf6fb64dfb3b90_mpkeys/mpkey0 /opt/marconid/etc/marconid/keys/mpkey
```

Run mcli again and you're good to go. Note that run_middleware can take up to 15 seconds to run.

```
$ ./mcli -console
$ process
$ run_meth
$ run_middleware
$ run_marconid
```

Network management actions will require Marconi tokens (marcos) to complete. If you're using the testnet you can [request that marcos be sent to your account](https://github.com/MarconiProtocol/wiki/wiki/Account-Management#fund-account). 
