## Initial Detection

- Found unusual disk space usage and traced it to:
  
  `/usr/local/bin/sim_disk_attack.sh` and `/usr/local/bin/tmp/sim_disk_attack.sh`

- Verified its presence with:

  `stat /usr/local/bin/sim_disk_attack.sh`

  `stat /usr/local/bin/tmp/sim_disk_attack.sh`

  ![image](https://github.com/user-attachments/assets/c38d85f2-a281-411a-8695-ee890379da73)

- Found it was actively running:

  ` pgrep -a -f sim_disk_attack.sh`

  ![image](https://github.com/user-attachments/assets/70a9b96f-745a-4774-b3ba-fb6bb5a5e100)

## Stopping the Malicious Script

- Terminated the process:

  `sudo kill -9 367533`

### Disabling the Auto-Restarting systemd Service

- Found it registered as a service:

  `sudo grep -r sim_disk_attack /etc/systemd/system/`

  ![image](https://github.com/user-attachments/assets/76eb6519-24bc-41ae-aa92-a3650910f2bc)

- Stopped and disabled the service:

  `sudo systemctl stop simdiskattack.service`

  `sudo systemctl disable simdiskattack.service`

  ![image](https://github.com/user-attachments/assets/76eb6519-24bc-41ae-aa92-a3650910f2bc)

- Removed the service file:

  `sudo rm /etc/systemd/system/simdiskattack.service`

  `sudo systemctl daemon-reload`

  `sudo systemctl mask simdiskattack.service`

  ![image](https://github.com/user-attachments/assets/2fffb132-8b46-4f97-97de-9ec102d2181a)

  ![image](https://github.com/user-attachments/assets/bd2b3d29-ea8c-437a-8098-a0d2de7a807f)

## Deleting the Scripts

- Deleted both script versions:

  `sudo rm -f /usr/local/bin/sim_disk_attack.sh`

  `sudo rm -f /usr/local/bin/tmp/sim_disk_attack.sh`  

  `sudo rmdir /usr/local/bin/tmp`

## Cleaning Up the diskbomb Directory

- The diskbomb directory was filling the disk.

- To delete it completely:

  `sudo rm -rf /var/tmp/diskbomb/`

   ![image](https://github.com/user-attachments/assets/b2b04394-c24a-45d9-8ab6-8670dc15ccd0)










