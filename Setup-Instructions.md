## Step 1 - Install Software

Create the directories for the Marconi components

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

Run mcli in download mode to get all of the required components. You'll be presented with several end user licenses that you can agree or disagree with at the risk of the software not working properly.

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

## Step 3 - Run Components With New Account

Exit mcli and re-launch mcli to run all the necessary components with the newly specified account

```
$ exit
```

Run mcli again and you're good to go. Note that run_middleware can take up to 15 seconds to run.

```
$ sudo ./mcli -console
$ process
$ run_meth
$ run_middleware
$ run_marconid
```

Network management actions will require Marconi tokens (marcos) to complete. If you're using the testnet you can [request that marcos be sent to your account](https://github.com/MarconiProtocol/wiki/wiki/Account-Management#fund-account). 
