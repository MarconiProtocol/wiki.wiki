Note that Ubuntu 16.04 is the only supported platform at the moment, but more platforms (including Cent OS 7) will be coming in the near future.

# Testnet Binaries

Refer to this wiki for [Setup Instructions](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions)

* [https://marconi.download](https://marconi.download)
* Download Command:
`$ curl -L https://marconi.download > marconi-testnet.tar.gz`
* 2.9MB
* SHA1: 8759f3a139256a3a62422543662fd75e71d4d0f9
* MD5: 47cd66081cadcee93209eea0ba7353f0

# Network Filters
Refer to this wiki on [using network filters](https://github.com/MarconiProtocol/wiki/wiki/Filters)

### Bitcoin Filter
* https://filters.marconi.download/btc_filter.so
* Download Command:
`$ curl -L https://filters.marconi.download/btc_filter.so > btc_filter.so`
* 6.4MB
* SHA1: eff2c5ccac28faffefdf9b09475a91004a58b46a
* MD5: 99f659f83acadba6311ee8829fd0e6d3

### Ethereum Filter
* https://filters.marconi.download/eth_filter.so
* Download Command:
`$ curl -L https://filters.marconi.download/eth_filter.so > eth_filter.so`
* 6.4MB
* SHA1: 040d513d05a25aa07f8e81d548bd3facd23b8a10
* MD5: b44760986358ee32d3eb114e90120851

### ICMP Filter
* https://filters.marconi.download/icmp_filter.so
* Download Command:
`$ curl -L https://filters.marconi.download/icmp_filter.so > icmp_filter.so`
* 6.4MB
* SHA1: 0c3a20b4a2ccf56da2ed460af66515158ae16060
* MD5: b2d4c56410a42f01dc9f99f2e720217f

# PGP/GPG Verification
You can use gpg to verify each of the binaries that make up Marconi.

1) Download the asc file for each binary
    * [mcli](https://s3.us-east-2.amazonaws.com/marconi.binary.signatures/mcli.asc)
        ```
        $ curl -L https://s3.us-east-2.amazonaws.com/marconi.binary.signatures/mcli.asc > mcli.asc`
        ```
    * [gmeth](https://s3.us-east-2.amazonaws.com/marconi.binary.signatures/gmeth.asc)
        ```
        $ curl -L https://s3.us-east-2.amazonaws.com/marconi.binary.signatures/gmeth.asc > gmeth.asc`
        ```
    * [middleware](https://s3.us-east-2.amazonaws.com/marconi.binary.signatures/middleware.asc)
        ```
        $ curl -L https://s3.us-east-2.amazonaws.com/marconi.binary.signatures/middleware.asc > middleware.asc`
        ```
    * [marconid](https://s3.us-east-2.amazonaws.com/marconi.binary.signatures/marconid_linux_amd64.asc)
        ```
        $ curl -L https://s3.us-east-2.amazonaws.com/marconi.binary.signatures/marconid_linux_amd64.asc > marconid_linux_amd64.asc`
        ```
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
