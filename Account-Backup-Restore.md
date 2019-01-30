Backing up your credentials is always a good idea since there is no way to recover any keys. Once they're gone, they're gone for good.

## Backup

All account information is stored in the `/opt/marconi/accounts` directory in a file called `Account_Key-<0x_ACCOUNT_ADDRESS`.

Backup this file to a safe location.

`cp /opt/marconi/accounts/Account_Key-<0x_ACCOUNT_ADDRESS> ~/SuperSafeBackup/Location/`

## Restore

1. Create the accounts directory

    `mkdir -p /opt/marconi/accounts`
2. Copy the backed up file to the accounts directory
    ```
    cp ~/SuperSafeBackup/Location/Account_Key-<0x_ACCOUNT_ADDRESS> /opt/marconi/accounts/
    ```
3. Launch mcli and export the account so it can be used
    ```
    # mcli -console
    $ $ credential
    $ account export <0x_ACCOUNT_ADDRESS>
    ```

    You can now send transactions, create networks, etc. using the restored account
