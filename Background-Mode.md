It's possible run all of the Marconi components in background mode. This enables a Marconi network to persist without open console sessions on each node.

Once a node has been [setup](https://github.com/MarconiProtocol/wiki/wiki/setup-instructions-Mainnet) and [has joined a Marconi network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network) via `mcli -console` just run the following commands:

### Start

```
$ ./mcli -mode=daemon -start marconid
$ ./mcli -mode=daemon -start middleware
$ ./mcli -mode=daemon -start gmeth
```

### Stop
```
$ ./mcli -mode=daemon -stop marconid
$ ./mcli -mode=daemon -stop middleware
$ ./mcli -mode=daemon -stop gmeth
```

### Restart
```
$ ./mcli -mode=daemon -restart marconid
$ ./mcli -mode=daemon -restart middleware
$ ./mcli -mode=daemon -restart gmeth
