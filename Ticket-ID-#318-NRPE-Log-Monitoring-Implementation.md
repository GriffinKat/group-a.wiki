# Steps to Implement NRPE Log Monitoring for Syslog

## Summary

As part of our proactive monitoring enhancement for database infrastructure, we identified a critical observability gap:

- No existing monitoring for critical log patterns in /var/log/syslog

- Delayed visibility into runtime errors such as ERROR, CRITICAL, and WARNING

- No alerting integration for log anomalies impacting database availability

This violates our operational goals for early detection and fast response to infrastructure incidents.

---

## Steps to Implement NRPE Log Monitoring for Syslog

### Identify Critical Log Patterns

Define the log patterns to detect in /var/log/syslog:

```bash
PATTERNS="ERROR|CRITICAL|WARNING"
```
---

### Document Normal vs. Abnormal Log Volumes

Define volume thresholds:

- OK: Less than 3 matches ✅

- WARNING: 3 to 9 matches ⚠️

- CRITICAL: 10 or more matches ❌

---

### Create a custom script to monitor critical log patterns

Create the script at `/usr/lib/nagios/plugins/check_db_syslog_patterns.sh`

```bash
#!/bin/bash

# Count how many lines in /var/log/syslog contain the words ERROR, CRITICAL, or WARNING
COUNT=$(grep -E "ERROR|CRITICAL|WARNING" /var/log/syslog | wc -l)

# If 10 or more matching lines, return CRITICAL (exit code 2)
if [ "$COUNT" -ge 10 ]; then
  echo "CRITICAL - $COUNT log entries"
  exit 2

# If 3 to 9 matching lines, return WARNING (exit code 1)
elif [ "$COUNT" -ge 3 ]; then
  echo "WARNING - $COUNT log entries"
  exit 1

# If fewer than 3 matches, return OK (exit code 0)
else
  echo "OK - $COUNT log entries"
  exit 0
fi
```
Make it executable:
```bash
sudo chmod +x /usr/lib/nagios/plugins/check_db_syslog_patterns.sh
```

![Screenshot 2025-05-21 133512](https://github.com/user-attachments/assets/013356a9-f78f-48f0-9879-03325c305e0a)

---

### Ensure Script Runs as `nagios` user

Make sure your script has the correct permissions:

```bash
sudo chown nagios:nagios /usr/lib/nagios/plugins/check_db_syslog_patterns.sh
```

```bash
sudo chmod 755 /usr/lib/nagios/plugins/check_db_syslog_patterns.sh
```

![Screenshot 2025-05-21 134009](https://github.com/user-attachments/assets/eeb61b90-774b-4dd7-b554-4af80c0edc1b)

Grant Read Access to `/var/log/syslog` for `nagios` user:
```bash
sudo usermod -aG adm nagios
```
**NOTE: Allows the nagios user to read `/var/log/syslog`, which is group-owned by `adm`**

Then reboot the system or log out the user session:

```bash
sudo logout
```
Just restarting the `nagios-nrpe-server` is not enough — group membership only applies after a new session is started (i.e., reboot or re-login)



