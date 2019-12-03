# Multi-Node Cluster in Hadoop 3.x

A Multi Node Cluster in Hadoop contains two or more datanodes in a distributed Hadoop environment. This is  used in organizations to store and analyse their huge volume of data. So knowing how to setup a multi-node Hadoop cluster is an important task.

# Prerequisites

We will need the following software and hardware as prerequisite to perform the activities. 
* Ubuntu 18.04.3 LTS ([Download Link](https://ubuntu.com/download/desktop)). 
* Hadoop-3.1.3 (Download Link)
* JAVA 8
* SSH
* At least 2 laptop/desktop connected by LAN/Wi-Fi

# Installations Steps

## Step 01: Installation of Ubuntu/OS in the machines

This step is very self-explanatory, as a first step we need to install Ubuntu or any other flavor of Linux you have chosen in both the nodes (Laptop/Desktop - will be referred as nodes from hereon). You can also install a lighter version of Ubuntu - Lubuntu if you are using old hardware where you are having difficulty installing Ubuntu. 

In my case I was using an old laptop of mine as the slave node and I had to install [Lubuntu](https://lubuntu.net/downloads/) and it worked without any issues.

## Step 02: Configuring hostnames.

Once OS is installed as a next step we should set the hostname for both the nodes. In my case I named the nodes as -
* masternode
* slave

command: `sudo vi /etc/hostname`

Reboot of the node is required after the hostname is updated.

** This step is optional if you have already put the hostnames during OS installation

## Step 03: Configuring IP address in the hosts file of the nodes.

Next we need to add the IPs of masternode and slavenode in the /ect/hosts file in both the nodes. 
**Command**: `sudo vi /etc/hosts`

In my case I added :-
`192.168.1.4		masternode` 
`192.168.1.23	slave`
 
Comment out all other entries you have in the hosts file in both the nodes.
**Command** to see the IP of the node: `ip addr show`

**_To be continued_**

