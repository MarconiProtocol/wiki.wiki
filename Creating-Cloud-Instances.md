When [creating a new network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network) you can use existing machines or create new cloud instances. The following are instructions for how to create instances with various cloud providers that have been tested to work with Marconi.

# OVH
We recommend using OVH as it is a cheaper alternative to AWS, but still offers a lot of functionality that works well with Marconi. If you want to experiment with a network where each node has a publicly facing external IP then you'll also want to use OVH.

### How to create an OVH instance
FILL ME IN


# AWS
Many people like using AWS because of the extensive suite of products & services that are offered or because they are already setup with AWS. Marconi also works great with AWS, but only with internal Amazon IP addresses. Marconi support for external facing public IPs will be coming shortly.

### How to create a AWS instance
1. Navigate to the AWS EC2 Console
2. Create a new EC2 Instace
    1. Choose AMI: "Ubuntu Server 16.04" with 64bit-x86 selected
    2. Choose Instance Type: t2.mirco or larger
    3. Click "Review and Launch"
    3. Configure Security Group
        1. Click "Create New Security Group"
        2. Name the group "marconi-testnet"
        3. Set the firewall rules to open following UDP and TCP ports are open (refer to screen shot below)
    4. Click "Review and Launch" - You can leave everything else as default
3. Repeat Step 2 for all instances you want to be part of the network
    1. When configuring the security group you can specify the existing "marconi-testnet" group instead of recreating the firewall rule for each instance
4. You can now follow steps on the wiki for [creating a network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network)

# VULTR
Many people like using AWS because of the extensive suite of products & services that are offered or because they are already setup with AWS. Marconi also works great with AWS, but only with internal Amazon IP addresses. Marconi support for external facing public IPs will be coming shortly.

### How to create an VULTR instance
FILL ME IN

### Notes
* We only support IPV4
* Min requirement is 1gb of memory