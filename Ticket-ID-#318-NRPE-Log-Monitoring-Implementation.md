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

- OK: Less than 3 matches

- WARNING: 3 to 9 matches

- CRITICAL: 10 or more matches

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
