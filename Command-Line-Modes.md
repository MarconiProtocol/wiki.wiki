## Overview

mcli has three different modes for issuing commands:
* **credential** - Credential Mode provides access to the `account` and `key` commands used to manage user accounts and nodeKeys respective. [Learn more about Credential Management](https://github.com/MarconiProtocol/wiki/wiki/Credential-Management#other-helpful-commands).
* **net** - Network Mode is for creating and managing Marconi networks. [Learn more about Network Management](https://github.com/MarconiProtocol/wiki/wiki/Network-Management).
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
