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

---

### Add NRPE Command Configuration

Update the `nrpe.cfg` file within the `nrpe` module on the `mgmt-a` server and add a new command definition for the syslog monitoring check.

```puppet
command[check_db_syslog_patterns]=/usr/lib/nagios/plugins/check_db_syslog_patterns.sh
```
![image](https://github.com/user-attachments/assets/f2931c07-cb22-4bd0-8b6c-20b972ec7155)

Execute the command on the `db-a` server to apply the updated `NRPE` module configuration.

```bash
sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-a --no-daemonize --verbose --onetime
```
![image](https://github.com/user-attachments/assets/0121628e-f1b9-4f5c-b518-6e655b0e7be0)

Restart the `nagios-nrpe-server`:

```bash
sudo systemctl restart nagios-nrpe-server.service
```
---

### Trigger a Manual Test

Run script manually:

```bash
sudo -u nagios /usr/lib/nagios/plugins/check_db_syslog_patterns.sh
```
Evidence before simulating an error:

![Screenshot 2025-05-21 141216](https://github.com/user-attachments/assets/410ad2b4-cae0-43b8-9a36-f58f4acfa917)

Simulate an error:

```bash
logger "ERROR: TEST ERROR MESSAGE"
```

![image](https://github.com/user-attachments/assets/4fad6783-f2e3-4ebe-bb98-01fccb97fcd5)

---

### Run Remote NRPE Test

From the mgmt server:

```bash
/usr/lib/nagios/plugins/check_nrpe -H db-a -c check_db_syslog_patterns
```
![image](https://github.com/user-attachments/assets/93385bc4-0520-4504-9004-05b90159b08f)

Evidence NRPE responds to checks within 3-10 second

![image](https://github.com/user-attachments/assets/f0906540-cdbc-40ab-ab05-e9ea44ab4a0f)

---

### Define Nagios Service in Puppet

Modify the `config.pp` file within the `nagios` module to add a service definition for monitoring syslog alerts

```puppet
  # Syslog alert service for db-a
  nagios_service { "syslog-alerts":
    service_description     => "Syslog Log Alerts",
    host_name               => "db-a",
    check_command           => "check_nrpe!check_db_syslog_patterns",
    max_check_attempts      => 3,
    retry_interval          => 1,
    check_interval          => 5,
    check_period            => "24x7",
    notification_interval   => 30,
    notification_period     => "24x7",
    notification_options    => "w,u,c,r",
    contact_groups          => "admins,slackgroup",
    target                  => "/etc/nagios4/conf.d/ppt_services.cfg",
    mode                    => "0644",
  }
```
![image](https://github.com/user-attachments/assets/1e753ea0-b65e-442d-866e-160de675834b)

Apply with:

```bash
sudo /opt/puppetlabs/bin/puppet agent --test
```

![image](https://github.com/user-attachments/assets/a3865789-814a-4601-b9b3-e03aef0f88bb)

Restart Nagios and Apache to Apply Service:

```bash
sudo systemctl restart nagios4.service
```

```bash
sudo systemctl restart apache2.service
```
---

### Validation Procedures for Syslog Monitoring

Use the logger command to simulate log entries:

```bash
logger "WARNING: TEST ERROR MESSAGE"
logger "ERROR: TEST ERROR MESSAGE"
logger "CRITICAL: TEST ERROR MESSAGE"
```
**Repeat the above to increase the number of matching entries (e.g., 10+ to reach CRITICAL threshold)**

Nagios WEB UI with `OK` status for 1 entry

![image](https://github.com/user-attachments/assets/9115a5f9-7a41-433c-8ddd-18e611be3f5a)

Nagios WEB UI with `WARNING` status for 4 entry

![image](https://github.com/user-attachments/assets/b5d4bee1-6a69-4aff-8658-3a691a148b32)

![image](https://github.com/user-attachments/assets/619f71e0-9612-4c19-8e91-f1ddcb140a05)

Nagios WEB UI with `CRITICAL` status for 10 entry

![image](https://github.com/user-attachments/assets/d815136f-7c01-416b-975b-bb3a19b32006)

![image](https://github.com/user-attachments/assets/e1036eb2-fe1a-4828-9527-75713aff64c3)

Slack notifications received:

![image](https://github.com/user-attachments/assets/a9f7aa5a-62bc-46e5-b664-80379cabc0a8)

---

### Cleanup After Testing

```bash
sudo truncate -s 0 /var/log/syslog
```

![image](https://github.com/user-attachments/assets/788540de-f250-4b37-8e39-8d553ebfda24)

---

## Ticket Reference- https://rt.dataraster.com/Ticket/Display.html?id=318

---