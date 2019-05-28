# Introduction

Marconi Protocol is a network. Marcos (MRC) is the fuel for that network. When you send transactions, create a network, or do anything else on the blockchain, you must pay for that computation. That payment is calculated in gas, and gas is always paid in MRC.

You are paying for the computation, regardless of whether your transaction succeeds or fails. Even if it fails, the miners must validate and execute your transaction, which takes computational power. You must pay for that computation just like you would pay for a successful transaction.

This fee is paid to the remote miners for mining transactions, putting them into blocks, and securing the blockchain.

# Overview

When you hear the term ‘gas’, the person speaking is either talking about:
* Gas Limit
* Gas Price

The total cost of a transaction (the “transaction fee”) is the Gas Limit * Gas Price.

You can think of the gas limit as the total amount of liters/gallons/units of gas a car can hold.

You can think of the gas price as the cost of that liter/gallon/unit of gas.

* With a car, it’s $2.50 (price) per gallon (unit).
* With Ethereum, it’s 20 GWEI (price) per gas (unit).

So let’s say you want to fill up your 10 gallon tank.
It would take 10 gallons of gas, at $2.50 each. That total would come out to $25.

Likewise, fulfilling a gas limit of 21000 means filling 21000 units of gas.
If each unit is set at 20 Gauss, your total would come out to 0.00042.

Therefore, the total transaction fee in this scenario would be 0.00042 MRC.

Sending tokens will typically take a gas limit of 50000 - 100000, so the total transaction fee increases to 0.001 MRC - 0.002 MRC.

## Gas Limit

The gas limit is called the limit because it’s the maximum amount of units of gas you are willing to spend on a transaction. This avoids situations where there is an error somewhere in a contract, and you end up spending 1 MRC, then 10 MRC, and then 1000 MRC, going in circles but arriving no where.

However, the units of gas necessary for a transaction are already defined by how much code is executed on the blockchain. If you do not want to spend as much on gas, lowering the gas limit won’t help much. You must include enough gas to cover the computational resources you use or your transaction will fail due to an ‘Out of Gas’ error.

## Gas Price

If you want to spend less on a transaction, you can do so by lowering the amount you pay per unit of gas. The price you pay for each unit increases or decreases how quickly your transaction will be mined.
During normal times, a gas price of:

* 40 Gauss will almost always get you into the next block.
* 20 Gauss will usually get you within the next few blocks.
* 2 Gauss will usually get you within the next few minutes.
