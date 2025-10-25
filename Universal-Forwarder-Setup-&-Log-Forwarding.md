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

### Using CLI
```bash
splunk add index linux_logs -auth admin:changeme
```
---

## 2️⃣ Install Splunk Universal Forwarder (Ubuntu)
```bash
# Download UF package
wget -O splunkforwarder.tgz 'https://download.splunk.com/products/universalforwarder/releases/9.2.0/linux/splunkforwarder-9.2.0-linux-2.6-x86_64.tgz'

# Extract to /opt
sudo tar -xvzf splunkforwarder.tgz -C /opt/

# Change to bin directory
cd /opt/splunkforwarder/bin

# Start for first time & accept license
sudo ./splunk start --accept-license

# Enable boot-start
sudo ./splunk enable boot-start
Note: During first startup, Splunk asks for an admin user. This user manages the forwarder service and applies configs.
````
---

## 3️⃣ Configure User Permissions for Log Access
```bash
# Check running user
ps -ef | grep splunkd

# Check syslog permissions
ls -l /var/log/syslog

# Add splunk user to 'adm' group (Ubuntu) to access syslog
sudo usermod -aG adm splunk
```
---

## 4️⃣ Configure Log Monitoring
###Option 1 – Using CLI
```bash
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/syslog -index linux_logs -sourcetype syslog -auth admin:changeme
```
### Option 2 – Using Configuration File
```bash
sudo nano /opt/splunkforwarder/etc/system/local/inputs.conf
```
Add:
```
ini
Copy code
[monitor:///var/log/syslog]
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
ini
Copy code
[tcpout]
defaultGroup = default-autolb-group

[tcpout:default-autolb-group]
server = <indexer_ip>:9997

[tcpout-server://<indexer_ip>:9997]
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