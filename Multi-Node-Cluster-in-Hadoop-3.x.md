# Multi-Node Cluster in Hadoop 3.x

A Multi Node Cluster in Hadoop contains two or more datanodes in a distributed Hadoop environment. This is  used in organizations to store and analyse their huge volume of data. So knowing how to setup a multi-node Hadoop cluster is an important task.

# Prerequisites

We will need the following software and hardware as prerequisite to perform the activities. 
* Ubuntu 18.04.3 LTS ([Download Link](https://ubuntu.com/download/desktop)). 
* Hadoop-3.1.3 ([Download Link](http://apache.cs.utah.edu/hadoop/common/current/hadoop-3.1.3.tar.gz))
* JAVA 8
* SSH
* At least 2 laptop/desktop connected by LAN/Wi-Fi

# Installations Steps

## Step 01: Installation of Ubuntu/OS in the machines

This step is very self-explanatory, as a first step we need to install Ubuntu or any other flavor of Linux you have chosen in both the nodes (Laptop/Desktop - will be referred as nodes from hereon). You can also install a lighter version of Ubuntu - Lubuntu if you are using old hardware where you are having difficulty installing Ubuntu. 

In my case I was using an old laptop of mine as the slave node and I had to install [Lubuntu](https://lubuntu.net/downloads/) and it worked without any issues.

**Please create an admin user in both the nodes preferably with the same username**

## Step 02: Configuring hostnames.

Once OS is installed as a next step we should set the hostname for both the nodes. In my case I named the nodes as -
* masternode
* slave

command: `sudo vi /etc/hostname`

Reboot of the node is required after the hostname is updated.

** This step is optional if you have already put the hostnames during OS installation

## Step 03: Configuring IP address in the hosts file of the nodes.

Next we need to add the IPs of masternode and slavenode in the /etc/hosts file in both the nodes. 
**Command**: `sudo vi /etc/hosts`

In my case I added :-
`192.168.1.4		masternode` 
`192.168.1.23	slave`
 
Comment out all other entries you have in the hosts file in both the nodes.
**Command** to see the IP of the node: `ip addr show`

## Step 04: Restart the sshd service in both the nodes.

Command: `service sshd restart`

## Step 05: Create the SSH Key in the master node and publish it in the slave node.

For this activity follow the below steps:-
* Command to generate SSH key in masternode: `ssh-keygen`
* It will ask for folder location where it will copy the keys, I entered /home/**username**/.ssh/id_rsa
* It will ask for pass phrase, keep it empty for simplicity.
* Next copy the newly generated public key to auth file in your users home/.ssh directory. Command: `cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys`
* Next execute - `ssh localhost` to check if the key is working.
* Next we need to publish the key to the slave node. Command : `ssh-copy-id -i $HOME/.ssh/id_rsa.pub <username>@slave`
* First time it will prompt you to enter the password and publish the key.
* Execute `ssh <username>@slave` again to check if you are able to loging without password. **This is very important. Withouth public key working the slavenode can not be added to the cluster later**


## Step 06: Download and install Java

## Step 07: Download the Hadoop 3.1.3 package in all nodes.

Login to each node and download and untar the Hadoop package.

`wget http://apache.cs.utah.edu/hadoop/common/current/hadoop-3.1.3.tar.gz`
`tar -xzf hadoop-3.1.3.tar.gz`


## Step 08: Add the Hadoop and Java paths in the bash file (.bashrc) on all nodes.

Command: `sudo vi .bashrc`

Environment Variables to Set in .bashrc

![image](https://user-images.githubusercontent.com/53963317/70157468-a62f7b80-16db-11ea-8479-dd8d95dfed17.png)

## Step 09: Set NameNode Location
Update your ~/hadoop/etc/hadoop/core-site.xml file to set the NameNode location to node-master on port 9000:
![image](https://user-images.githubusercontent.com/53963317/70157991-7fbe1000-16dc-11ea-8ae0-a841ae9383cd.png)

## Step 10: Set path for HDFS
Edit hdfs-site.conf to add the following:

    <configuration>
        <property>
            <name>dfs.namenode.name.dir</name>
            <value>/home/hadoop/data/nameNode</value>
        </property>

        <property>
            <name>dfs.datanode.data.dir</name>
            <value>/usr/local/hadoop/data/dataNode</value>
        </property>

        <property>
            <name>dfs.replication</name>
            <value>1</value>
        </property>
    </configuration>


## Step 11: Set YARN as Job Scheduler
Edit the ~/hadoop/etc/hadoop/mapred-site.xml, setting YARN as the default framework for MapReduce operations:

    <configuration>
        <property>
            <name>mapreduce.framework.name</name>
            <value>yarn</value>
        </property>
        <property>
            <name>yarn.app.mapreduce.am.env</name>
            <value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value>
        </property>
        <property>
            <name>mapreduce.map.env</name>
            <value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value>
        </property>
        <property>
            <name>mapreduce.reduce.env</name>
            <value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value>
        </property>
    </configuration>

## Step 12: Configure YARN
Edit yarn-site.xml, which contains the configuration options for YARN. In the value field for the yarn.resourcemanager.hostname, replace 192.168.1.4 with the IP address of node-master:

    <configuration>
        <property>
            <name>yarn.acl.enable</name>
            <value>0</value>
        </property>
        <property>
            <name>yarn.resourcemanager.hostname</name>
            <value>192.168.1.4</value>
        </property>

        <property>
            <name>yarn.nodemanager.aux-services</name>
            <value>mapreduce_shuffle</value>
        </property>
    </configuration>`

## Step 13: Configure Workers
The file workers is used by startup scripts to start required daemons on all nodes. Edit ~/hadoop/etc/hadoop/workers to include both of the nodes:


## Step 14: Update the JAVA_HOME in /usr/local/hadoop/etc/hadoop/hadoop-env.sh

## Step 15: Format HDFS
Command: `hdfs namenode -format`

## Step 16: Start and Stop HDFS

## Step 17: Put and Get Data to HDFS

**_To be continued_**