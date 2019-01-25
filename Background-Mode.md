It's possible run all of the Marconi components in background mode. This enables a Marconi network to persist without open console sessions on each node.

Once a node has been [setup](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions) and [has joined a Marconi network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network) via `mcli -console` just run the following commands:

### Start

```
# ./mcli -mode=daemon -start p_marconid
# ./mcli -mode=daemon -start p_middleware
# ./mcli -mode=daemon -start p_gmeth
```

### Stop
```
# ./mcli -mode=daemon -stop p_marconid
# ./mcli -mode=daemon -stop p_middleware
# ./mcli -mode=daemon -stop p_gmeth
```