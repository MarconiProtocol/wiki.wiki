# Testnet Binaries

Refer to this wiki for [Setup Instructions](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions)

## v0.1
| Download Link | Platform | Size | SHA1 Checksum | MD5 Checksum |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| [marconi-testnet.tar.gz](https://marconi.download) | Ubuntu 16.04 | 2.9MB | 8759f3a139256a3a62422543662fd75e71d4d0f9 | 47cd66081cadcee93209eea0ba7353f0 |
| [btc_filter.so](https://filters.marconi.download/btc_filter.so) | Ubuntu 16.04 |  6.4MB | eff2c5ccac28faffefdf9b09475a91004a58b46a | 99f659f83acadba6311ee8829fd0e6d3 |
| [eth_filter.so](https://filters.marconi.download/eth_filter.so) | Ubuntu 16.04 |  6.4MB | 040d513d05a25aa07f8e81d548bd3facd23b8a10 | b44760986358ee32d3eb114e90120851 |
| [icmp_filter.so](https://filters.marconi.download/icmp_filter.so) | Ubuntu 16.04 |  6.4MB | 0c3a20b4a2ccf56da2ed460af66515158ae16060 | b2d4c56410a42f01dc9f99f2e720217f |x``````x


| ASC Download Link |
| ------------- |
| [mcli.asc](https://s3.us-east-2.amazonaws.com/marconi.binary.signatures/mcli.asc) |
| [gmeth.asc](https://s3.us-east-2.amazonaws.com/marconi.binary.signatures/gmeth.asc) |
| [middleware.asc](https://s3.us-east-2.amazonaws.com/marconi.binary.signatures/middleware.asc) |
| [marconid.asc](https://s3.us-east-2.amazonaws.com/marconi.binary.signatures/marconid_linux_amd64.asc) |


**Release Notes**
* Initial release of the Developer Testnet includes a complete blockchain with the Marconi Client (mcli), MarconiD, Middleware, and Go-Marconi.
* Testnet provides developers the tools to solve numerous use cases such as connecting hybrid clouds


# PGP/GPG Verification
You can use gpg to verify each of the binaries that make up Marconi.

1) Download the asc file for each binary

2) The following script will verify each of the four marconi binaries against their asc files. Run the following script from the directory where you have downloaded each asc file.
    ```
    #!/bin/bash
    BIN_PATH="/opt/marconi/bin"

    echo -e "\n[ Verifying... ]"
    echo -e "\n[ mcli ]"
    gpg --verify mcli.asc                   $BIN_PATH/mcli
    echo -e "\n[ marconid ]"
    gpg --verify marconid_linux_amd64.asc   $BIN_PATH/marconid_linux_amd64
    echo -e "\n[ middleware ]"
    gpg --verify middleware.asc             $BIN_PATH/middleware
    echo -e "\n[ gmeth ]"
    gpg --verify gmeth.asc                  $BIN_PATH/gmeth

    echo -e "\n[ Thank you, come again ]"

    ```
