**WARNING** Remember your password.

If you lose the password used to secure your account, you will not be able to access that account. It is not possible to access your account without a password and there is no way to recover a lost password.

## Prerequisites
Download the [latest release](https://github.com/MarconiProtocol/wiki/wiki/Releases-Mainnet) and [configure Marconi](https://github.com/MarconiProtocol/wiki/wiki/setup-instructions-Mainnet)

All of the following commands are accessible from `credential` mode. [Learn more about command line modes](https://github.com/MarconiProtocol/wiki/wiki/Command-Line-Modes).

# Account Commands

## Creating a new account

`Usage: account create`

Create an account that you can use to hold marcos and manage networks. _Do not forget your password as there is no way to recover a lost password._

Example
```
$ mcli -console
> j credential
> account create
Please enter a password for this account:
************
Please confirm the password:
************
0x51Cf1a31fD3A81412F16562067Cf6FB64DfB3B90
```

After creating an account it's good practice to [create a backup](https://github.com/MarconiProtocol/wiki/wiki/Account-Backup-and-Restore) if this isn't a test account.

## Unlock Account

`Usage: account unlock <0x_ACCOUNT_ADDRESS>`

Unlock an account so that it can be used for various actions such as creating a network.

Example
```
$ mcli -console
> j credential
> account unlock 0x3c5358ebE9c7751fBaedDa74DB47199B3E0D0318
Please enter your account password:
************
Account unlocked: true
```

## List all accounts

`Usage: account list`

List all of the accounts that are on the current machine.

Example
```
$ mcli -console
> j credential
> account list
Accounts:
0                              0x3c5358ebe9c7751fbaedda74db47199b3e0d0318
```

## Check Balance

`Usage: account balance <0x_ACCOUNT_ADDRESS>`

Example
```
$ mcli -console
> j credential
> account balance 0x62cB8831CD8ed1b96020FD39bf9adDEB9c012C07
```

## Sending Marcos

`Usage: account send <0x_SENDER_ADDRESS> <0x_DEST_ADDRESS> <AMOUNT_IN_MARCOS> <GAS_LIMIT> <GAS_PRICE>`

Example
```
$ mcli -console
> j credential
> account send 0x62cB8831CD8ed1b96020FD39bf9adDEB9c012C07 0x4e5e2dee662f1be960afe1c1162db4a36c14fe39 100 30000 10000000000
```

Recommended Gas Price: 10000000000
Recommended Gas Limit: 30000


For the Testnet you can [request Marcos](https://github.com/MarconiProtocol/wiki/wiki/Credential-Management#fund-account) to explore the Marconi Protocol. More details about how to mine Marcos will be available closer to the Mainnet launch.

If you're unsure how much to set for the gas price or limit go to the [Testnet Block Explorer](https://explorer.testnet1.marconi.org/home) or [Mainnet Block Explorer](https://explorer.marconi.org/home) to view the gas price & limit for the latest block and calculate your settings accordingly.

## Transaction Receipts

`Usage: account receipt <0x_TRANSACTION_HASH>`

Example

```
$ mcli -console
> j credential
> account receipt 0x4e5e2dee662f1be960afe1c1162db4a36c14fe39e
```

# Fund Account
Certain network actions such as creating a new network will require Marcos. Developers can request Marcos in a Testnet wallet by emailing their **account address** to testnet@marconi.org.

If you don't know your account address, run the following:

```
$ mcli -console
> j credential
> account list
```

To verify the balance in your account, run the following:

```
> account balance <0x_ACCOUNT_ADDRESS>
```

It may take up to 24 hours before Marcos are deposited. If you haven't received any Marcos after 24 hours please email us again at testnet@marconi.org.

# Key Commands

## Generate NodeKeys

`Usage: key generate <0x_ACCOUNT_ADDRESS>`

Create a new set of keys to identify a node on the network and output the NodeID (hash of the public key).

_Example:_
```
$ mcli -console
> j credential
> key generate 0x62cB8831CD8ed1b96020FD39bf9adDEB9c012C07
```

To generate a key AND use it for the current machine pass the `use` parameter at the end of the command.

_Example:_
```
> key generate 0x62cB8831CD8ed1b96020FD39bf9adDEB9c012C07 use
```

## Use NodeKeys

`Usage: key use <0x_ACCOUNT_ADDRESS>`

Bring up a selector where you can choose which set of nodekeys to use for the current machine.

_Example:_
```
$ mcli -console
> j credential
> key use 0x7c3031e6f4e28d3ceef5b4a452499cdd0e71a803
nodekeys associated with this account:
nodeIDs:
0       Nx0a150e819460d8b9ec0aac551acbbf38c2bfcf4b
1       Nx5ce84c07d4be6b1241c3cbabe8b776d111b69643

Please 'Enter' to use nodekey 0 or specify a different one (e.g. '1', '2'):
Please enter your account password: ****
Marconi Key mpkey0 exported to: /opt/marconi/etc/marconid/keys
```

## List NodeKeys

`Usage: key list <0x_ACCOUNT_ADDRESS>`

Display all of the nodekeys associated with an account.

_Example:_
```
$ mcli -console
> j credential
> key list 0x7c3031e6f4e28d3ceef5b4a452499cdd0e71a803
nodeIDs:
0       Nx0a150e819460d8b9ec0aac551acbbf38c2bfcf4b
1       Nx5ce84c07d4be6b1241c3cbabe8b776d111b69643
```

## Export NodeKeys

`Usage: key export <0x_ACCOUNT_ADDRESS>`

Export all nodeKeys associated with this account to /opt/marconi/accounts/Account_key-<0x_ACCOUNT_ADDRESS>_mpkeys/

_Example:_
```
$ mcli -console
> j credential
> key export 0x7c3031e6f4e28d3ceef5b4a452499cdd0e71a803
Please enter your account password: ****

Exported 2 keys to:
/opt/marconi/accounts/Account_Key-0x7c3031e6f4e28d3ceef5b4a452499cdd0e71a803_mpkeys
```
