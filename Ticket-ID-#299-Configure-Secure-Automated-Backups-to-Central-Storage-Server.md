## Initial Server Setup

1. Access the offsite backup server at 20.40.64.18 using group credentials.

2. Change default password (p@ssword@oe2) immediately.

   Use command `passwd` to change the password.

3. Create organized directory structure (e.g., /home/group-x/{mgmt,app,db,backup})

   ![image](https://github.com/user-attachments/assets/a20e288a-0a6c-44f2-9277-ca7b4c3f70ca)

## Secure Authentication
1. Generate SSH key pairs on each source server(apps-a, mgmt-a, db-a and backup-a)
   
   `ssh-keygen -t rsa -b 4096 -C "server-name"`
   
2. Deploy public keys to offsite backup server's authorized_keys

   `sudo cat ~/.ssh/id_rsa.pub | ssh group-a@20.40.64.18 "cat >> ~/.ssh/authorized_keys"`

3. Verify passwordless SSH connectivity
  
   ![image](https://github.com/user-attachments/assets/6b85d68d-8d2b-4c1f-a7a7-3da5c7062b17)

4. Private keys stored with 600 permissions
  
   Use the following commands to copy the private key to a different location and limiting permissions.

   `sudo cp ~/.ssh/id_rsa /etc/backup/.ssh/id_rsa`

   `sudo chmod 700 /etc/backup/.ssh`

   `sudo chmod 600 /etc/backup/.ssh/id_rsa`

   ![image](https://github.com/user-attachments/assets/bdb7b661-434a-4a87-ac9c-984c44f62d6d)

## Backup Script Development

   Create custom rsync scripts for each server type:
   
   Include:
   * Nagios/Puppet custom configurations
   * ownCloud data and metadata
   * MySQL database dumps (more on this in the next lab)
   * Critical system configs and data

   **Backup Script for apps-a server:**

   ```
     #!/bin/bash
     exec >> /var/log/backup.log 2>&1

     RSYNC_OPTS="-avz -e \"ssh -i /etc/backup/.ssh/id_rsa\""
     DEST="group-a@20.40.64.18:/home/group-a/app"

     # 4x Daily Backups
     rsync $RSYNC_OPTS /var/www/owncloud/ $DEST/owncloud/
     rsync $RSYNC_OPTS /etc/apache2/ $DEST/apache2/
     rsync $RSYNC_OPTS /etc/php/7.4/ $DEST/php/
     rsync $RSYNC_OPTS /etc/puppetlabs/ $DEST/etc/puppetlabs/
     rsync $RSYNC_OPTS /opt/puppetlabs/ $DEST/opt/puppetlabs/
     rsync $RSYNC_OPTS /etc/nagios/nrpe.cfg $DEST/nrpe/
     rsync $RSYNC_OPTS /usr/lib/nagios/plugins/ $DEST/nagios-plugins-lib/
     rsync $RSYNC_OPTS /etc/nagios-plugins/ $DEST/nagios-plugins/
     
     # Weekly (Sunday only)
     DAY=$(date +%u)
     if [ "$DAY" -eq 7 ]; then
        rsync $RSYNC_OPTS /etc/ufw/ $DEST/ufw/
        rsync $RSYNC_OPTS /etc/hosts $DEST/system-config/
        rsync $RSYNC_OPTS /etc/hostname $DEST/system-config/
     fi
   ```

   ![image](https://github.com/user-attachments/assets/f321ac6e-60d3-442d-a281-767530755cdf)


   **Backup Script for mgmt-a server:**

   ```
     #!/bin/bash
     exec >> /var/log/backup.log 2>&1

     RSYNC_OPTS="-avz -e \"ssh -i /etc/backup/.ssh/id_rsa\""
     DEST="group-a@20.40.64.18:/home/group-a/mgmt"

     # Daily backups
     rsync $RSYNC_OPTS /etc/puppetlabs/ $DEST/etc/puppetlabs/
     rsync $RSYNC_OPTS /opt/puppetlabs/ $DEST/opt/puppetlabs/
     rsync $RSYNC_OPTS /etc/nagios4/ $DEST/nagios4/
     rsync $RSYNC_OPTS /etc/nagios-plugins/ $DEST/nagios-plugins/
     rsync $RSYNC_OPTS /usr/lib/nagios/plugins/ $DEST/nagios-plugins-lib/
     rsync $RSYNC_OPTS /etc/ntp.conf $DEST/ntp/

     # Weekly (Sunday)
     DAY=$(date +%u)
     if [ "$DAY" -eq 7 ]; then
        rsync $RSYNC_OPTS /etc/ufw/ $DEST/ufw/
        rsync $RSYNC_OPTS /etc/hosts $DEST/system-config/
        rsync $RSYNC_OPTS /etc/hostname $DEST/system-config/
     fi
   ```

   ![image](https://github.com/user-attachments/assets/4c874032-a5cf-41a7-90e3-7e70da92bac8)

   Similary, below is the screenshot of the backup script for db-a and backup-a server respectively.

   ![image](https://github.com/user-attachments/assets/f26dd55f-7d5b-4a27-a78d-52be994d5242)

   ![image](https://github.com/user-attachments/assets/6c4212c9-7a00-4d75-81dd-e4e04ee6f00d)


## Automation & Monitoring

   * Implement Puppet module to:

     * Distribute backup scripts

     * Configure cron jobs (4x daily staggered schedule)
 
     * Set up log rotation for backup operations

      **Create a backup module in Puppet Master as shown below and place the backup scripts in the files directory inside the module. Also, create a file 
      for log rotation settings** 
       
      ![image](https://github.com/user-attachments/assets/3ef2c2dd-1984-4f63-9bab-b667e643c751)

      The content of log rotation file is shown below:

      ![image](https://github.com/user-attachments/assets/d283130e-7572-4109-86a5-7641f8a52101)

      **Configure the init.pp file to carry out the backup and setup cron jobs**

      ![image](https://github.com/user-attachments/assets/48798424-d5ea-4642-85a3-d1bd490cf01c)

      **Edit the site.pp file to include the backup module in Puppet Master and Agents**

      ![image](https://github.com/user-attachments/assets/21c6e14f-79e1-4acc-bfd0-24fee195481f)
     
   * Validation
     * Test backup integrity checks

       
![image](https://github.com/user-attachments/assets/5bd19f66-942e-4929-afad-e71bca5555ec)

     * Verify restore procedures
     * Document backup/restore workflows







