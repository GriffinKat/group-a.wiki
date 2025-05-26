# Unexpected Downtime on Critical Services — Suspected Security Attack

## Trigger/Root Cause(s)

During investigation, two malicious scripts were found on the database server (db-a). These were deployed as custom `systemd`services:

- `/etc/systemd/system/simdiskattack.service`

- `/etc/systemd/system/simmariadbattack.service`

The associated scripts were located in:

- `/usr/local/bin/tmp/sim_disk_attack.sh`

- `/usr/local/bin/tmp/sim_mariadb_attack.sh`

Contents of the scripts:

- `sim_disk_attack.sh`: This script continuously created random 10MB binary files in /var/tmp/diskbomb/ using dd and /dev/urandom, rapidly consuming disk space.

- `sim_mariadb_attack.sh`: This script repeatedly checked if MariaDB was active, then set the directory permissions of /var/lib/mysql to 000, effectively breaking the database. It attempted to restart MariaDB afterward, entering a failure loop.

![image](https://github.com/user-attachments/assets/9ae68837-7775-4a9b-a7b3-c65dfbfe018f)

---

## Impact

- Affected System: `db-a`

- Impacted Services: MariaDB, disk space availability

- Effect: MariaDB was inaccessible due to permission change on /var/lib/mysql, and disk space was rapidly filled by the disk attack script, leading to 
  potential service instability and monitoring failures.

## Detection

- Notification was received via the team's monitoring Slack channel, indicating critical services were down.

![image](https://github.com/user-attachments/assets/2f03bd29-cbdd-42a4-8eb7-387d7d90ef9a)

- Service failure was then confirmed through the Nagios Web UI.

![image](https://github.com/user-attachments/assets/e9e217db-5e0d-4d16-b3ef-5716f18a4eb8)

- Investigated disk space usage: 

```bash
sudo du -h --max-depth=1 /var
```
![image](https://github.com/user-attachments/assets/dbb1f4bc-dc8d-49cd-8188-a6210335546d)

- Analyzed timestamp and metadata of `/var/tmp/diskbomb` directory:

```bash
stat /var/tmp/diskbomb/
```

![image](https://github.com/user-attachments/assets/bd1f7de0-828d-4923-a60e-cb0172313796)

- Verified diskbomb-related commands using:

```bash
sudo grep -r "/var/tmp/diskbomb" /etc /root /home /usr/local /opt 2>/dev/null
```

![image](https://github.com/user-attachments/assets/83fcb376-b630-4076-96e3-a6b9ee5a7c44)

- Confirmed .service configuration pointing to the malicious script:

```bash
sudo grep -r "/usr/local/bin/tmp/sim_disk_attack.sh" /etc/systemd/system /lib/systemd/system /usr/lib/systemd/system 2>/dev/null
```

![image](https://github.com/user-attachments/assets/31b0c50a-49ea-4866-8e11-a7a8b366693c)

- While detecting and tracing the disk attack, the `sim_mariadb_attack.sh` and corresponding systemd service were also discovered in the same 
  `/usr/local/bin/tmp` directory, confirming parallel impact on MariaDB functionality.

- Reviewed the scripts:

![image](https://github.com/user-attachments/assets/5256f3eb-db40-44c8-a9e6-e2d1dee61464)

![image](https://github.com/user-attachments/assets/43863202-a3b2-49d2-9a5d-cba25537dfcf)

---

## Resolution Steps

- Investigated and confirmed the malicious `systemd` services:

```bash
sudo systemctl stop simdiskattack.service
sudo systemctl status simdiskattack.service
```

![image](https://github.com/user-attachments/assets/87b16a3c-a126-479d-bcb2-6126cb1a31f8)

- Disabled and removed the services:

![image](https://github.com/user-attachments/assets/3153223b-6253-4dc3-b352-379b488f8cc4)

![image](https://github.com/user-attachments/assets/c45221a7-b15c-4635-9bbf-178c903d2147)

- Reloaded the systemd daemon:

```bash
sudo systemctl daemon-reload
```

![image](https://github.com/user-attachments/assets/52d6d7f8-1ff8-4867-991e-02adb9326c43)

- Removed the script and generated diskbomb content:

![image](https://github.com/user-attachments/assets/0102041f-f562-4a57-9738-5f439363bb84)

![image](https://github.com/user-attachments/assets/ae17cfea-8c6e-4e7e-ad01-5f6677f453b6)

- Diskspace error was removed confirmed by the WEB UI:

![image](https://github.com/user-attachments/assets/b214355f-04e3-4b1d-8df6-ff70a2b30764)

- Followed similar steps for mitigating the mariadb service attack:

![image](https://github.com/user-attachments/assets/15db94c5-e146-498e-a23a-49507bec2430)

![image](https://github.com/user-attachments/assets/afa254ff-718a-47ea-8b25-d7df615e7308)

![image](https://github.com/user-attachments/assets/b763f398-c69c-4794-b92b-443aec1938e3)

- Restored correct MariaDB permissions:

```bash
sudo chown -R mysql:mysql /var/lib/mysql
sudo find /var/lib/mysql -type d -exec chmod 750 {} \;
sudo find /var/lib/mysql -type f -exec chmod 640 {} \;
```

- Restarted MariaDB and verified access restored:

```bash
sudo systemctl restart mariadb.service
```

![image](https://github.com/user-attachments/assets/bd7135e0-4a1f-40f9-b295-4462e7b0e987)

![image](https://github.com/user-attachments/assets/b563c0fc-8218-44b3-be82-6068a9e9e0d1)

---

- Correspondence with Affected Parties:

  - Notified team member of discovery and actions taken
  - Shared progress updates on Teams during incident

![image](https://github.com/user-attachments/assets/3df0b23d-9044-4da8-ab5f-306565906756)

![image](https://github.com/user-attachments/assets/d566834c-841e-4b85-a6a6-8e56883a3275)

![image](https://github.com/user-attachments/assets/e09efd5f-6979-44e0-9c76-25b12d776fae)

![image](https://github.com/user-attachments/assets/0bf4bcf6-afdf-452d-8699-3e34f912613d)

---

## Sub-Tickets

- Linked Sub-Ticket: `apps-a` server outage, assigned to separate team member

🔗 https://github.com/GriffinKat/group-a/wiki/Sub%E2%80%90Ticket-ID-%23345:-Investigate-Possible-Security-Breach-%E2%80%93-Service-Outage-on-DB%E2%80%90A-server

---

## Time Taken

- 3.5 hours (Investigation, resolution, communication)

---

## Lessons Learned

- Systemd can be used as a persistence mechanism for attacks or simulations

- Script-based privilege actions must be clearly communicated or tracked

## Tools / Action Items / Commands used

`systemctl`, `chmod`, `chown`, `rm`, `bash_history`, `find`, `grep`, `stat`, `du`

- Suggested actions:

  - Audit who has permission to deploy systemd services

  - Implement logging or alerting on new .service file creation

  - Confirm whether this was an internal test and improve change tracking

---

## Ticket Reference - https://rt.dataraster.com/Ticket/Display.html?id=340

---

