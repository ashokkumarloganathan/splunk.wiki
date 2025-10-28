# Session 4 - Forward Syslogs to Splunk Indexer and Deploy Configurations Using Splunk Deployment Server

Before proceeding with the lab please update your lab config with the following steps

``` bash
cd Downloads
apt install unzip
wget https://github.com/ashokkumarloganathan/splunk/archive/refs/heads/main.zip
unzip main.zip
cd splunk-main
chmod +x ./lab.sh
./lab.sh
```
you need to start the lab from following path from next time onwards

```bash
/Downloads/splunk-main
```
---
## Configure Splunk to receive Syslogs from Ubuntu 

### Enable Syslog port on Splunk Indexer 

Option 1

* From indexer GUI click settings --> Data --> Data Inputs
* Local Inputs TCP --> Add New
* Select TCP & Enter Port as 514 skip all other fields and Click Next
* On the Source Type as select and select syslog as a source type
* Scroll Down to Index Section click Create New Index in Index Name type syslog and click Save
* Click Review and then submit 

now we have successfully create a new input port and index to receive the syslogs from ubuntu machine. 

Option 2
* From indexer GUI click settings --> Data --> Forwarding and Receiving
* Under Receive data Select Configure Receiving
* Click New Receiving Port 
* enter port no as 514 and click Save

### Setup Ubuntu to send syslogs to splunk

All Ubuntu Os will have syslog configured by default - you can confirm this by running 

```bash
sudo systemctl status rsyslog
```

if this service is not installed the you can install it by running the following command

```bash
apt update
apt install rsyslog -y
```

if the server is not running you can use the following command to start the service

```bash
sudo systemctl start rsyslog
```
now its time to add the splunk indexer ip into syslog config to send the logs,the following command creates a new syslog config file.

```bash
echo '*.* @@100.100.100.100:514' | sudo tee /etc/rsyslog.d/60-forward-to-splunk.conf
```
Double @@ means TCP; single @ means UDP.

restart the syslog process

```bash
sudo systemctl restart rsyslog
```

## Verify the logs received in Splunk

open Splunk UI select Search & Reporting --> in the search bar 

```spl
index = syslog
```
this should show us the logs received from ubuntu machine.

