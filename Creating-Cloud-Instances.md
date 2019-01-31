When [creating a new network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network) you can use existing machines or create new cloud instances. The following are instructions for how to create instances with various cloud providers that have been tested to work with Marconi.

# OVH
We recommend using OVH as it is a cheaper alternative to AWS, but still offers a lot of functionality that works well with Marconi. If you want to experiment with a network where each node has a publicly facing external IP then you'll also want to use OVH.

### How to create an OVH instance
1. Log into the OVH control panel. Check out the [OVH getting started guide](https://docs.ovh.com/gb/en/public-cloud/getting_started_with_public_cloud_logging_in_and_creating_a_project/) if you've never created an OVH account before.

2. Add a Server. This can be a Cloud or Dedicated server. Check out the [creating an instance guide](https://docs.ovh.com/gb/en/public-cloud/create_an_instance_in_your_ovh_customer_account/) if needed.

3. Configure the Server
    1. Choose Ubuntu 16.04 as the unix distribution
    2. Choose any region you like
    3. Any set of specs will be sufficient

4. Log in to the machine. Check out the [logging in guide](https://docs.ovh.com/gb/en/public-cloud/first-login/) if needed.

5. Repeat Steps 1-4 for all instances you want to be part of the network

6. You can now follow steps on the wiki for [creating a network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network)

# DigitalOcean

### How to create a DigitalOcean instance
1. Log into the Digital Ocean control panel. You can [sign up here](https://cloud.digitalocean.com/registrations/new) if you've never created a DigitalOcean account before.

2. We recommend [creating a new project](https://www.digitalocean.com/docs/projects/quickstart/) to organize your resources

3. Click "Get Started with a Droplet" and configure it
    1. Choose "Ubuntu 16.04 x64" as the distribution
    2. Any of the Standard Droplet configurations (including the lowest end one) will be sufficient
    3. Choose any region you like
    4. Configure a SSH key if you don't want to use login credentials.
    5. Specify the number of Droplets that you'd like to create and enter a hostname for each one
    6. All other settings can use the defaults

4. Login to each machine. If you opted to use login credentials instead of a SSH key the password was emailed to you.

5. You can now follow steps on the wiki for [creating a network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network)


# AWS
Many people like using AWS because of the extensive suite of products & services that are offered or because they are already setup with AWS. You can follow the steps below to deploy an AWS instance.

### How to create a AWS instance
1. Navigate to the AWS EC2 Console
2. Create a new EC2 Instace
    1. Choose AMI: "Ubuntu Server 16.04" with 64bit-x86 selected
    2. Choose Instance Type: t2.mirco or larger
    3. Click "Review and Launch"
    3. Configure Security Group
        1. Click "Edit security groups"
        2. Select "Create a new security group"
        2. Name the group "marconi-testnet"
        3. Set the firewall rules to open the following ports:
            
            * TCP: 10004, 23200, 24802, 28902, 24000-31919, 22
            * UDP: 24000-31919
            * See [security group screenshot](https://s3.us-east-2.amazonaws.com/marconi-files/github-assets/cloud-instance-setup/aws_firewall_rules.png)
    4. Click "Review and Launch" - You can leave everything else as default
3. Repeat Step 2 for all instances you want to be part of the network
    1. When configuring the security group you can specify the existing "marconi-testnet" group instead of recreating the firewall rule for each instance
4. You can now follow steps on the wiki for [creating a network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network)

Please note Amazon has it's own NAT system for assigning public IP address. This means there are challenges when trying to connect different data centers or regions together. We have worked around this and support external IP address with Amazon instances & cloud providers using OpenStack. We'll be adding support in the near future for connecting instances between different Amazon regions

# Google Compute Engine

### How to create a Google Compute instance
1. Log into [Google Compute Engine](https://console.cloud.google.com/compute)

2. Create a new VM instance
    1. Select "VM instances" from the left side menu
    2. Select "Create Instance" on the top bar menu
    3. Select the desired machine specifications
    4. Select Ubuntu 16.04 LTS as the "Boot Disk" image

3. Once the VM instance is available, you can access it through the provided browser SSH terminal.

    Optional: You can setup SSH key pair to access the instance through a 3rd party app. Click on "Compute Engine" -> "Metadata" in the left side menu and then go to the "SSH Keys" tab to add your public key to an instance.

4. (Optional) By default the VMs are assigned an ephemeral external ip address, if you want to setup a static IP you can reserve one. Refer to the [docs here](https://cloud.google.com/compute/docs/ip-addresses/reserve-static-external-ip-address#reserve_new_static).

5. Create a firewall rule to enable traffic to ports:
    1. Go to https://console.cloud.google.com/networking/firewalls
    2. Click "create firewall rules"
        * Change "Targets" to "All instances in the network"
        * Set "Source IP ranges" to "0.0.0.0/0". _The "/0" at the end is important._
        * Under "Protocols and ports" set:
            * TCP: 10004, 23200, 24802, 28902, 24000-31919, 22
            * UDP: 24000-31919
    3. Confirm the firewall rules are applied to your instance
        * Goto the "VM instances" page
        * Under the context menu for your instance, select "View Network Details"

6. Repeat steps 2-3(4) for any new instances you want to create

7. You can now follow steps on the wiki for [creating a network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network)

# Azure

### How to create an Azure instance

1. Navigate to the [Microsoft Azure Portal](https://portal.azure.com/)
2. Go to the "Virtual Machines" page
3. Click on the "Add" button
4. Choose Image: "Ubuntu Server 16.04 LTS"
5. Choose a VM size: B1ms or higher
6. Fill in all other sections (Disks, Networking, Management, etc.) as needed. You can use the defaults for everything.
7. Click "Review + Create"
8. Once the instance is created and deployed, go to the Network Security Group for the new instance.
    * Add a new security rule which allow the following ports (inbound and outbound):
        * TCP: 10004, 23200, 24802, 28902, 24000-31919, 22
        * UDP: 24000-31919
        * See the [security group screenshot](https://s3.us-east-2.amazonaws.com/marconi-files/github-assets/cloud-instance-setup/azure_firewall_rules.png) to confirm your settings.
9. Repeat steps 2-9 for any new instances you want to create
10. You can now follow steps on the wiki for [creating a network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network)

# Kubernetes

### How to create Kubernetes containers

The following steps will use Google K8s to create three servers for testing. Adjust the steps as needed.

1. Configure Google Project
    _You will need a Google Cloud project even if you are using Kubernetes in a non-Google environment._

    1. Log in to [Google Compute Engine](https://console.cloud.google.com/compute) and create a new project or select an existing project
    1. Click on "APIs & Services" -> "Library" in the left side menu
    2. Search for "Kubernetes Engine API" 
    3. Click "Enable" button
2. On the you cloud instance
    1. Install the [Google Cloud SDK](https://cloud.google.com/sdk/docs/downloads-apt-get)
    2. Install [Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
    3. Run `gcloud auth configure-docker` to setup docker to [authenticate to the Google Cloud Container Registry](https://cloud.google.com/container-registry/docs/advanced-authentication)
    4. Create a Dockerfile:
        Run `vim Dockerfile` and paste the following:

        ```
        FROM ubuntu:16.04

        RUN apt-get update && apt-get install -y openssh-server curl net-tools iputils-ping
        RUN mkdir /var/run/sshd
        RUN echo 'root:password' | chpasswd
        RUN sed -i 's/PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config
        # SSH login fix. Otherwise user is kicked off after login
        RUN sed 's@session\s*required\s*pam_loginuid.so@session optional pam_loginuid.so@g' -i /etc/pam.d/sshd
        ENV NOTVISIBLE "in users profile"
        RUN echo "export VISIBLE=now" >> /etc/profile
        EXPOSE 22 10004 23200 24802 28902 24000:31919
        EXPOSE 24000:31919/udp
        CMD ["/usr/sbin/sshd", "-D"]
        ```
    5. Run `export PROJECT_ID="$(gcloud config get-value project -q)"`
    6. Run `sudo docker build -t gcr.io/${PROJECT_ID}/ubuntu:v1 .`
    7. Run `sudo docker push gcr.io/${PROJECT_ID}/ubuntu:v1`
3. In the Google Cloud UI
    1. Click on "Kubernetes Engine" -> "Clusters" in the left side menu
        1. Click on "Create cluster"
        2. Set "Number of nodes" to 3
        3. Set "Machine type" to "2vCPU with 7.5GB memory dropdown" or greater
        4. Click "Create"
    2. Click on "Workloads" in the left side menu
        1. Click on "Deploy"
        2. Click on "SELECT" and then choose the docker image that you created earlier
        3. Click "Continue"
        4. Specify "ubuntu-1" as the application name and "app" key value
        5. Click on "DEPLOY"
    3. On the "Deployment details" page 
        1. Click on the "ACTIONS" dropdown in the top menu and then click on "Autoscale"
        2. Set the minimum number of pods to 3 and click "AUTOSCALE"
        3. There's a "Managed Pods" section which lists all of the pods in this workload. For each of the three pods:
            1. Click on the name
            2. Click on "KUBECTL" in the top menu and click on "Exec"
            3. In the console window replace "-- ls" with "-it -- /bin/bash" and press enter to get a console session to the pod
    
4. You can now follow steps on the wiki for [creating a network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network)



# VULTR

### How to create an VULTR instance
1. Create and fund an account on https://www.vultr.com. Make sure to verify your email address using the confirmation email they send.
2. Use this Vultr guide for [creating an ssh key](https://www.vultr.com/docs/how-do-i-generate-ssh-keys)
3. Create as many cloud instances as needed
    1. Select Ubuntu 16.04 as the operating system
    2. Use at least 2 GB of ram per instance
    3. Any server location is fine
    4. Configure the SSH key generated in Step 2
4. Repeat Step 3 for each instance you'd like to be part of the network
5. You can now follow steps on the wiki for [creating a network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network)


# AWS Lightsail

### How to create a Lightsail instance
1. Navigate to the AWS Lightsail console
2. Create new lightsail instance
    1. Choose platform: linux/unix
    2. Select "OS Only" blueprint "Ubuntu 16.04 LTS"
    3. Use existing or create new SSH key and upload to use with instance.
    4. Choose instance: $5 plan (1GB ram, 1v cpu, 40GB ssd, 2TB transfer) or higher
    5. Review and click on "Create Instance"
    6. Configure ports to open once the instance is created.
      1. Click on the newly created instance, and go to its "networking" tab
      2. Add the following firewall rules to open the required ports and save
          * TCP: 10004, 23200, 24802, 28902, 24000-31919, 22
          * UDP: 24000-31919
3. Repeat Step 2 for all Lightsail instances you want as part of the network.
4. SSH into the instances using the SSH key specified for the instances with user "ubuntu". You can now follow steps on the wiki for [creating a network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network)


# Alicloud

### How to create a Alicloud instance
1. Navigate to the [Alibaba Cloud](https://alibabacloud.com) console
2. Click on "Elastic Compute Service" in the left side menu
    1. Click on "Create Instance"
    2. Click on the "Custom" tab at the top
    3. Click on "Pay-As-You-Go".
    4. Select any of the "Entry-Level (Shared)" instances that have more than 2GB of memory
    5. Set the number of target units to 3
    6. Select Public Image Ubuntu 16.04 64bit
    7. Click on "Next: Networking"
3. Click on "Create Security Group"
    1. On the new page click on "Create Security Group"
    2. Name your security group "Marconi Testnet" and then click "Create"
    3. Click on "Create Rules Now" and to open ingress traffic for the following ports:
      * TCP: 10004, 23200, 24802, 28902, 24000-31919, 22
      * UDP: 24000-31919
4. Back on the "Elastic Compute Service" page click on "Select Security Group" and select the newly created group
5. Click on "Next: System Configuration"
    1. Set a password or create a keypair for authentication
    2. Click on "Preview" in the bottom of the window
6. Accept the TOS and then Click on "Create Instance"
7. You can now follow steps on the wiki for [creating a network](https://github.com/MarconiProtocol/wiki/wiki/Create-A-Network)
