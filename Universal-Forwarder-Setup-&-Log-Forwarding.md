# Splunk Admin Lab – Session 3: Universal Forwarder Setup & Log Forwarding

This session covers:

- Creating a new index in Splunk Enterprise (GUI & CLI)  
- Installing Splunk Universal Forwarder on Ubuntu  
- Configuring log collection using **inputs.conf**  
- Forwarding logs to indexer using **outputs.conf**  
- Understanding user permissions for log access  
- Verifying data ingestion in Splunk  

---

## 1️⃣ Create a New Index

### Using GUI
1. Login to Splunk Web: `http://<indexer_ip>:8000`  
2. Go to **Settings → Indexes → New Index**  
3. Enter:
   - **Index Name:** `linux_logs`  
   - Leave other settings as default  
4. Click **Save**

---

## 2️⃣ Install Splunk Universal Forwarder (Ubuntu)

```bash
# Download UF package

wget -O splunkforwarder-10.0.1-c486717c322b-linux-amd64.deb "https://download.splunk.com/products/universalforwarder/releases/10.0.1/linux/splunkforwarder-10.0.1-c486717c322b-linux-amd64.deb"

# Install
sudo apt install ./splunkforwarder-10.0.1-c486717c322b-linux-amd64.deb

# Change to bin directory
cd /opt/splunkforwarder/bin

# Start for first time & accept license & Enable the Universal Forwarder to start on system start up

sudo ./splunk enable boot-start --accept-license --answer-yes


```
Note: During first startup, Splunk asks for an admin user. This user manages the forwarder service and applies configs.

---

## 3️⃣ Configure User Permissions for Log Access


```bash
# Check running user
ps -eo user:20,pid,cmd | grep splunkd

# Check permissions
ls -l /var/log/apache2/access.log

# Check the membership of adm group
getent group adm

# Add splunk user to 'adm' group (Ubuntu) to access syslog
sudo usermod -aG adm splunkforwarder
```
---

## 4️⃣ Configure Log Monitoring

### Configuration File

```bash
sudo nano /opt/splunkforwarder/etc/system/local/inputs.conf
```
Add:
```
[monitor:///var/log]
index = linux_logs
sourcetype = syslog
disabled = false
```
---

## 5️⃣ Configure Forwarding to Indexer
```bash
sudo nano /opt/splunkforwarder/etc/system/local/outputs.conf

```
Add:
```
[tcpout]
defaultGroup = default-autolb-group
[tcpout:default-autolb-group]
server = 100.100.100.100:9997
[tcpout-server://100.100.100.100:9997]
```
---
##6️⃣ Restart Universal Forwarder
```bash
sudo /opt/splunkforwarder/bin/splunk restart
```
---
##7️⃣ Verify Data in Splunk Web
Search in Search & Reporting app:

```spl
index=linux_logs | stats count by host, sourcetype
``
You should see syslog events from your Ubuntu machine.

##8️⃣ Useful CLI Checks
```bash
# Check forwarder-server connection
/opt/splunkforwarder/bin/splunk list forward-server

# List monitored inputs
/opt/splunkforwarder/bin/splunk list monitor

# View forwarder logs
tail -f /opt/splunkforwarder/var/log/splunk/splunkd.log
```
---

## Uninstalling Universal Forwarder

The default installation path is /opt/splunkforwarder

Verify the Forwarder Type
```bash
/opt/splunkforwarder/bin/splunk version
```


2️⃣ Stop the Forwarder

Before removing it, stop the service:
```bash
sudo /opt/splunkforwarder/bin/splunk stop
```
if the above fails then try the following as it might have been installed as a systemd service:
```
sudo systemctl stop SplunkForwarder
```
3️⃣ Disable Auto Start (if configured)
```
sudo /opt/splunkforwarder/bin/splunk disable boot-start
```

or if it used systemd:
```
sudo systemctl disable SplunkForwarder
```
4️⃣ Remove the Installation

Once it’s stopped, remove the UF directory:
```
sudo rm -rf /opt/splunkforwarder
```

If it was installed via .deb or .rpm package:

🔹 On Ubuntu / Debian
```
sudo dpkg -r splunkforwarder
```
6️⃣ Verify Removal
```
ps -ef | grep splunk
```

You shouldn’t see any running Splunk processes.

And the folder should be gone:
```
ls /opt | grep splunk
```
---



