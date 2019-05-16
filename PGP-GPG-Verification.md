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
