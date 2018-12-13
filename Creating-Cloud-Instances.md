When [creating a new network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network) you can use existing machines or create new cloud instances. The following are instructions for how to create instances with various cloud providers that have been tested to work with Marconi.

# OVH
We recommend using OVH as it is a cheaper alternative to AWS, but still offers a lot of functionality that works well with Marconi. If you want to experiment with a network where each node has a publicly facing external IP then you'll also want to use OVH.

### How to create an OVH instance
If you’ve never used OVH before, check out their [getting started guide](https://docs.ovh.com/gb/en/public-cloud/getting_started_with_public_cloud_logging_in_and_creating_a_project/) and walk through [creating an instance](https://docs.ovh.com/gb/en/public-cloud/create_an_instance_in_your_ovh_customer_account/) and [logging in](https://docs.ovh.com/gb/en/public-cloud/first-login/).

The basic steps are:

1. Log into the OVH control panel.

2. Choose "Ubuntu 16.04" as the operating system. You can use any region or combination of regions. We happened to pick Canada for both machines. The lowest specs also work fine, which at the time of writing were 2 GB ram for each machine, priced at $3.50 per month which can be billed hourly.

3. Log in to both of the new machines (take advantage of the above guides if necessary).

4. Make sure the machines can ping one another. If you’re logged in and have forgotten the IP address, a handy command to find it is “ifconfig”.

From machine 1:

$ ping <IP_machine_2>

From machine 2:

$ ping <IP_machine_1>

If the pings worked, then from this point you can follow our <step-by-step guide><link> for creating an mPipe between two machines.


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
        3. Set the firewall rules to open the following ports are open:
            
            TCP: 24802, 28902, 10004, 23200, 22 (optional)
            
            UDP: 24000-31919

            ![AWS Firewall Rules](https://s3.us-east-2.amazonaws.com/marconi-files/github-assets/cloud-instance-setup/aws_firewall_rules.png)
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