This guide will help you get started mining for Marconi Coins using your GPU and Marconi Pool.

Official mining binaries have been provided, but you can also compile from source using the [marconi-stak repo](https://git.marconi.org/marconiprotocol/marconi-stak).

For general information about Marconi mining please refer to the [Mining Overview](https://github.com/MarconiProtocol/wiki/wiki/Mining-Overview).


# Prerequisites
* Windows 7 or 10
* NVIDIA GTX 1060 or higher OR AMD RX 480/580 or higher
* 1GB Memory

# How to Mine

## Step 1 - Create Marconi Account

Depending on where you are mining, follow the [Mainnet setup guide](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions-Mainnet) or [Testnet setup guide](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions-Testnet) to create an account for your mined coins

## Step 2 - Install Dependencies
Install OpenSSL if it's not already available on the machine.

1. Go to https://wiki.openssl.org/index.php/Binaries.
2. Click on link https://indy.fulgan.com/SSL for the pre-compiled binary without external dependencies.
3. Download the OpenSSL zip for your specific environment (e.g. openssl-1.0.2r-x64_86-win64.zip).
4. Extract the zip file and copy "libeay32.dll" and "ssleay32.dll" to "C:\Windows\System32".

## Step 3 - Download Miner

1. Download and un-zip

    _NVIDIA_

    ```
    https://marconi.download/marconi-stak/1.0.1/marconi-stak-v1.0.1-windows-cuda.tar.gz
    ```

    _AMD_
    ```
    https://marconi.download/marconi-stak/1.0.1/marconi-stak-v1.0.1-windows-amd.tar.gz
    ```
    _If you'd like to mine on the Testnet please refer to the [Mining Releases](https://github.com/MarconiProtocol/wiki/wiki/Mining-Releases) for the appropriate download URL_

## Step 4 - Install GPU Drivers

_NVIDIA_

1. Download and install CUDA Toolkit from link below (Pick your Windows version):
```
https://developer.nvidia.com/cuda-downloads?target_os=Windows&target_arch=x86_64
```

2. Download and Install Nvidia Driver from link below (Pick your GPU model):
```
https://www.nvidia.com/Download/index.aspx
```

_AMD_
1. Download and Install AMD Driver (Pick your GPU model):
```
https://www.amd.com/en/support
```

## Step 5 - Update Settings

Open the pools.txt config file with your favorite editor and:
1. Update `0x_ACCOUNT_ADDRESS` with your account address from Step 1
2. Update `MINER_NAME` with a name for this miner (limit to 8 characters, letters, numbers and "-" only)
3. Update the `7777` port in the `pool_address` with the port that corresponds to your mining hardware

    | Port Number | GPU Tier | Sample Hardware |
    | ---- | ---- | ----|
    | 7777 | Single GPU | Low-end AMD RX 400/500, NVIDIA GTX 6/7/9/10 Series |
    | 9999 | Multiple GPUs | High-end AMD RX400/500 & AMD RX VEGA, NVIDIA Multi-GPU GTX 9/10 series |


    It's important to choose the appropriate port for your hardware. Using higher hashing power hardware on lower difficulty ports may result share submissions being throttled.

    If you are submitting shares successfully then suddenly receiving `Result rejected by the pool.` messages, this is a symptom of shares being backlogged. Consider using a higher difficulty.

## Step 6 - Start Miner

* Double-click marconi-stak.exe

When prompted you can setup a web-based mining UI if desired.

## Step 7 - Check Progress & Payouts

1. Check Progress

    Visit https://pool1.marconi.org and search for your account address

2. Check Payouts

    Payouts occur multiple times every day. Visit https://pool1.marconi.org or https://explorer.marconi.org and search for your account address to view payouts

_If you're mining on the Testnet refer to the [Testnet Resources](https://github.com/MarconiProtocol/wiki/wiki/Mainnet-Testnet-Resources) wiki for the appropriate URLs_
