## Overview

mcli has three different modes for issuing commands:
* **credential** - Credential Mode provides access to the `account` and `key` commands used to manage user accounts and nodeKeys respective. The [Account Management](https://github.com/MarconiProtocol/wiki/wiki/Account-Management#other-helpful-commands) page contains more information on these commands.
* **net** - Network Mode is for creating and managing Marconi networks. The [Network Management](https://github.com/MarconiProtocol/wiki/wiki/Network-Management) page contains more information on these commands.
* **process** - Process Mode which is for launching and stopping Marconi components

## Changing Modes
To change modes type `$` and the name of the mode you want to switch to. 

## Example Usage

Launch mcli and switch to Credential Mode to create an account

```
# mcli -console
$ $ credential
$ account create
```