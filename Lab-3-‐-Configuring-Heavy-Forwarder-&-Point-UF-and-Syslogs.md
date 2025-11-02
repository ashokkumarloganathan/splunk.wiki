This session covers how to configure and install Splunk Heavy forwarder and re-point the splunk ip from previous all in one splunk instance to a heavy forwarder and view the logs in splunk search head.

## Start The Lab

Run the lab.sh and choose the appropriate option to start or stop the lab.
```bash
./lab.sh
```
The script has the following options.
```bash
"1. Go To Lab Menu:"
```

Choose the Option 1 to go to Lab Menu and select the Lab 3

```bash
Start The Lab.
-----------------------
Choose the Lab to Start
1. Lab 1 - Configuring Universal Forwarder in Ubuntu:
2. Lab 2 - Configuring Splunk to Receive Syslogs:
3. Lab 3 - Setting Up Splunk Heavy Forwarder:
-----------------------
```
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

Choose 1 to Start Lab 3
## Configuring Heavy Forwarder

### Enable Syslog port on Splunk Heavy Forwarder 

* From indexer GUI (http://192.168.255.103:8000) click settings --> Data --> Data Inputs
* Local Inputs UDP --> Add New
* Select UDP & Enter Port as 514 skip all other fields and Click Next
* On the Source Type as select and select linux_messages_syslog as a source type
* Scroll Down to Index Section choose main
* Click Review and then submit 

### Enable Heavy Forwarder to forward the logs to splunk indexer

* From indexer GUI (http://192.168.255.103:8000) click settings --> Forwarding and Receiving -->
* Add Indexer IP 192.168.255.100:9997 and click Save


## Setup Ubuntu to send syslogs to splunk

edit the syslog config file using below command

```bash
rm -f /etc/rsyslog.d/60-forward-to-splunk.conf
echo '*.* @192.168.255.100:514' | sudo tee /etc/rsyslog.d/60-forward-to-splunk.conf
```
restart the syslog process

```bash
sudo systemctl restart rsyslog
```

## Verify the logs received in Splunk

open Splunk UI select Search & Reporting --> in the search bar 

```spl
index = main
```
this should show us the logs received from ubuntu machine.

