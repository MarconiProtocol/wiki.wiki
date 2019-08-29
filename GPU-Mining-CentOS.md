This guide will help you get started mining for Marconi Coins using your GPU and Marconi Pool.

Official mining binaries have been provided, but you can also compile from source using the [marconi-stak repo](https://git.marconi.org/marconiprotocol/marconi-stak).

For general information about Marconi mining please refer to the [Mining Overview](https://github.com/MarconiProtocol/wiki/wiki/Mining-Overview).


# Prerequisites
* CentOS 7
* NVIDIA GTX 1060 or higher OR AMD RX 480/580 or higher
* 1GB Memory

# How to Mine

## Step 1 - Create Marconi Account

Depending on where you are mining, follow the [Mainnet setup guide](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions-Mainnet) or [Testnet setup guide](https://github.com/MarconiProtocol/wiki/wiki/Setup-Instructions-Testnet) to create an account for your mined coins

## Step 2 - Install Dependencies

```
$ sudo yum update -y
$ sudo yum install -y centos-release-scl epel-release libmicrohttpd-devel openssl-devel hwloc-devel wget curl kernel-devel dkms
$ sudo yum groupinstall "Development Tools"
```

## Step 3 - Download Miner

1. Download

    _NVIDIA_

    ```
    $ curl -L https://marconi.download/marconi-stak/0.1.1/marconi-stak-v0.1.1-centos.7.0-generic-nvidia.tar > marconi-stak.tar
    ```

    _AMD_
    ```
    $ curl -L https://marconi.download/marconi-stak/0.1.1/marconi-stak-v0.1.1-centos.7.0-generic-amd.tar > marconi-stak.tar
    ```
    _If you'd like to mine on the Testnet please refer to the [Mining Releases](https://github.com/MarconiProtocol/wiki/wiki/Mining-Releases) for the appropriate download URL_

2. Untar

    ```
    $ tar xvf marconi-stak.tar
    ```

## Step 4 - Install GPU Drivers

_NVIDIA_

1. Download and install CUDA Toolkit. Note that the following steps can take 5-10 minutes to complete.
```
$ wget https://developer.nvidia.com/compute/cuda/10.1/Prod/local_installers/cuda-repo-rhel7-10-1-local-10.1.105-418.39-1.0-1.x86_64.rpm
$ sudo rpm -i cuda-repo-rhel7-10-1-local-10.1.105-418.39-1.0-1.x86_64.rpm
$ sudo yum clean all
$ sudo yum install -y cuda
```

2. Install Drivers
```
$ wget http://us.download.nvidia.com/XFree86/Linux-x86_64/418.74/NVIDIA-Linux-x86_64-418.74.run
// reboot the machine
$ bash NVIDIA-Linux-x86_64-418.74.run
```

_AMD_
1. Download AMD Drivers
```
$ curl -LH 'Referer: https://www.amd.com/' https://www2.ati.com/drivers/linux/rhel7/amdgpu-pro-16.40-348864.tar.xz > amdgpu-pro-16.40.tar.xz
```

2. Extract
    ```
    $ tar -Jxvf amdgpu-pro-16.40.tar.xz
    ```

3. Install Drivers
    Run the following command from the unzipped directory. Note that this can take 5-10 minutes to complete.
    ```
    $ wget ftp://ftp.icm.edu.pl/vol/rzm3/linux-slc/centos/7.3.1611/os/x86_64/Packages/xorg-x11-server-Xorg-1.17.2-22.el7.x86_64.rpm
    $ sudo yum remove -y xorg-x11-server-Xorg
    $ sudo yum install -y xorg-x11-server-Xorg-1.17.2-22.el7.x86_64.rpm
    $ cd amdgpu-pro-16.40-348864 && ./amdgpu-pro-install -y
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

_NVIDIA_
```
$ ./marconi-stak
```

_AMD_

sudo is required, otherwise a segmentation fault may occur
```
$ sudo ./marconi-stak
```

When prompted you can setup a web-based mining UI if desired.

## Step 7 - Check Progress & Payouts

1. Check Progress

    Visit https://pool1.marconi.org and search for your account address.

2. Check Payouts

    Payouts occur multiple times every day. Visit https://pool1.marconi.org or https://explorer.marconi.org and search for your account address to view payouts.

_If you're mining on the Testnet refer to the [Testnet Resources](https://github.com/MarconiProtocol/wiki/wiki/Mainnet-Testnet-Resources) wiki for the appropriate URLs_.
