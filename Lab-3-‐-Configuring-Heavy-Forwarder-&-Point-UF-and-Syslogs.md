This session covers how to forward the logs from syslog sources to Splunk indexer, Applicable to systems in which we cannot install universal forwarders.

## Start The Lab

Run the lab.sh and choose the appropriate option to start or stop the lab.

chmod +x *.sh
./lab.sh

The script has the following options.

"1. Go To Lab Menu:"

Choose the Option 1 to go to Lab Menu and select the Lab 2

Start The Lab.
-----------------------
Choose the Lab to Start
1. Lab 1 - Configuring Universal Forwarder in Ubuntu:
2. Lab 2 - Configuring Splunk to Receive Syslogs:
3. Lab 3 - Setting Up Splunk Heavy Forwarder:
-----------------------

Under Each Lab choose the appropriate option

please use the menu below to navigate through the lab options
-----------------------
1. Start The Lab:
2. Check The Status:
3. Access DVWA CLI:
4. Access Splunk CLI:
5. Access Splunk HF CLI:
6. Stop The Lab:
-----------------------

Choose 1 to Start Lab 2

### Enable Syslog port on Splunk Indexer 

Option 1

* From indexer GUI (http://192.168.255.100:8000) click settings --> Data --> Data Inputs
* Local Inputs TCP --> Add New
* Select TCP & Enter Port as 514 skip all other fields and Click Next
* On the Source Type as select and select syslog as a source type
* Scroll Down to Index Section click Create New Index in Index Name type syslog and click Save
* Click Review and then submit 

now we have successfully create a new input port and index to receive the syslogs from ubuntu machine. 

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
echo '*.* @@192.168.255.100:514' | sudo tee /etc/rsyslog.d/60-forward-to-splunk.conf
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

