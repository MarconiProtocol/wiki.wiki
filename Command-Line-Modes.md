# Overview

mcli has three different modes for issuing commands:
* **credential** - Credential Mode provides access to the `account` and `key` commands used to manage user accounts and nodeKeys respective
* **net** - Network Mode is for creating and managing Marconi networks
* **process** - Process Mode which is for launching and stopping Marconi components

# Changing Modes
To change modes type `$` and the name of the mode you want to switch to. 

# Example Usage

Launch mcli and switch to Credential Mode to create an account

```
# mcli -console
$ $ credential
$ account create
```