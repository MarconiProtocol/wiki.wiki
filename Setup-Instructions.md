## Step 1 - Prep Your System

Prep your system

```
$ sudo mkdir /opt/marconid
$ cd /opt/marconid
$ sudo chown $USER /opt/marconid
$ sudo chgrp $USER /opt/marconid
```

Downloaded the binaries. The URL is available on the [releases page](https://github.com/MarconiProtocol/wiki/wiki/Releases).

`$ wget <url_from_releases_page>`

Untar the tar ball

`$ tar -zxvf mcli.tar.gz`

Download all of the required components. You'll be presented with several end user licenses that you can agree or disagree with at the risk of the software not working properly.

`$ ./mcli --mode=download`

## Step 2 - Create Account & Key Pairs

Launch mcli and create your first account

```
$ ./mcli -console
$ meth
$ account create
```

It's important to not forget the password used to create your account as this cannot be recovered. Note the pub key hash as it is your unique identifier and will be referenced later.

Generate a key pair for the account

```
$ key generate_mpkey 0x51Cf1a31fD3A81412F16562067Cf6FB64DfB3B90
```
Make the newly generated active

```
$ key use_mpkey 0x51Cf1a31fD3A81412F16562067Cf6FB64DfB3B90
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

Run mcli again and you're good to go. Note that run_middleware can take up to 15 seconds to run.

```
$ ./mcli -console
$ process
$ run_meth
$ run_middleware
$ run_marconid
```

Network management actions will require Marconi tokens (marcos) to complete. If you're using the testnet you can [request that marcos be sent to your account](https://github.com/MarconiProtocol/wiki/wiki/Account-Management#fund-account). 
