The Marconi account contains public and private keys associated with your wallet and also the NodeIDs for interacting with a Marconi Network. Backing up your credentials is always a good idea since there is no way to recover any keys. Once they're gone, they're gone for good.

## Backing up an account

All account & wallet information is stored in the `/opt/marconi/accounts` directory in a file called:

`Account_Key-<0x_ACCOUNT_ADDRESS>`

Backup this file to a safe location.

`$ cp /opt/marconi/accounts/Account_Key-<0x_ACCOUNT_ADDRESS> ~/SafeBackupLocation/`

## Restoring an account

1. Install `mcli`

    Follow Step 1 of the [Setup Instructions](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions-Mainnet) to install mcli on a machine.
2. Create the accounts directory where your existing account will be restored to

    `$ mkdir -p /opt/marconi/accounts`
3. Copy the backed up file to the accounts directory
    ```
    cp ~/SafeBackupLocation/Account_Key-<0x_ACCOUNT_ADDRESS> /opt/marconi/accounts/
    ```
4. Launch mcli and export the account so it can be used
    ```
    $ mcli -console
    > j credential
    > account export <0x_ACCOUNT_ADDRESS>
    ```
5. Sync blockchain state

    Start `gmeth` and `middleware` to begin syncing blockchain data

    ```
    > j process
    > start gmeth
    > start middleware
    ```

You can now send transactions, create networks, etc. using the restored account
