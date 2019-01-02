**WARNING** Remember your password.

If you lose the password used to secure your account, you will not be able to access that account. It is not possible to access your account without a password and there is no way to recover a lost password.

## Prerequisites
Download the [latest release](https://github.com/MarconiProtocol/wiki/wiki/Releases) and [configure Marconi](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions)

## Creating a new account

`Usage: account create`

Create an account that you can use to hold marcos and manage networks. _Do not forget your password as there is no way to recover a lost password._

Example
```
# mcli -console
$ gmeth
$ account create
Please enter a password for this account:
************
Please confirm the password:
************
0x51Cf1a31fD3A81412F16562067Cf6FB64DfB3B90
```

# Other Helpful Commands
## Unlocking a new account

`Usage: account unlock <ACCOUNT ADDRESS>`

Unlock an account so that it can be used for various actions such as creating a network.

Example
```
# mcli -console
$ gmeth
$ account unlock 0x3c5358ebE9c7751fBaedDa74DB47199B3E0D0318
Please enter your account password: 
************
Account unlocked: true
```

## Listing all accounts

`Usage: account list`

List all of the accounts that are on the current machine

Example
```
# mcli -console
$ gmeth
$ account list
Accounts:
0                              0x3c5358ebe9c7751fbaedda74db47199b3e0d0318
```

## Check Balance

`Usage: get_balance <0xYOUR_ADDRESS>`

Example
```
# mcli -console
$ gmeth
$ get_balance 0x62cB8831CD8ed1b96020FD39bf9adDEB9c012C07
```

## Sending Marcos

`Usage: send_transaction <0xYOUR_ADDRESS> <0xTARGET_ADDRESS> <AMOUNT_IN_MARCOS> <GAS_LIMIT> <GAS_PRICE>`

Example
```
# mcli -console
$ gmeth
$ send_transaction 0x62cB8831CD8ed1b96020FD39bf9adDEB9c012C07 0x4e5e2dee662f1be960afe1c1162db4a36c14fe39 100 21000 10000000000
```

For the Testnet you can [request Marcos](https://github.com/MarconiProtocol/wiki/wiki/Account-Management#fund-account) to explore the Marconi Protocol. More details about how to mine Marcos will be available closer to the Mainnet launch.

If you're unsure how much to set for the gas price or limit go to the [Testnet Block Explorer](https://explorer.testnet.marconi.org/home) to view the gas price & limit for the latest block and calculate your settings accordingly.

## Transaction Receipts

`Usage: get_transaction_receipt <0xTRANSACTION_HASH>`

Example

```
# mcli -console
$ gmeth
$ get_transaction_receipt 0x4e5e2dee662f1be960afe1c1162db4a36c14fe39e
```

## Exporting Keys

`Usage: key export_gmrckey <0xYOUR_ADDRESS> <GO-MARCONI_DATA_DIR_PATH>`

Example
```
# mcli -console
$ gmeth
$ key export_mpkey 0x51Cf1a31fD3A81412F16562067Cf6FB64DfB3B90
Please enter your account password:
****
Marconi Keys successfully exported, please check your accounts directory
$
```

# Fund Account
Certain network actions such as creating a new network will require Marcos. Developers can request Marcos in a Testnet wallet by emailing their **account address** to testnet@marconi.org.  

If you don't know your account address, run the following

```
# mcli -console
$ gmeth
$ account list
```

To verify the balance in your account, run the following

```
# mcli -console
$ gmeth
$ get_balance <ACCOUNT ADDRESS>
```

It may take up to 24 hours before Marcos are deposited. If you haven't received any Marcos after 24 hours please email us again at testnet@marconi.org.

 
