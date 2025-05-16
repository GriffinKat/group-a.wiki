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

   ![image](https://github.com/user-attachments/assets/37980e23-96b8-45ec-ae9b-720445e4cbe5)

   **Backup Script for mgmt-a server:**

   ![image](https://github.com/user-attachments/assets/a27b4273-a710-4813-badb-321686715de9)

   Similary, below is the screenshot of the backup script for db-a and backup-a server respectively.

   ![image](https://github.com/user-attachments/assets/f0816240-537b-4fc9-84cc-1fb359fa4c22)

   ![image](https://github.com/user-attachments/assets/eebcc77f-baa4-487f-8b69-a5541197f8d8)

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
        
       Below are the screenshots of successful distribution of scripts using puppet and setting up cron jobs for running the script 4 times daily.

       ![image](https://github.com/user-attachments/assets/f0882c68-a49a-40c3-8c91-ce89451ef43f)

       ![image](https://github.com/user-attachments/assets/e3fcbc42-d2ab-418a-af8a-fb41368f9181)

       ![image](https://github.com/user-attachments/assets/11f774d6-b753-4eae-badd-61ba773368d0)

       ![image](https://github.com/user-attachments/assets/60ba70f8-6010-4d2a-844e-aab185c096b2)

       ![image](https://github.com/user-attachments/assets/13859d68-0514-4b87-9176-cad5fc9fc368)

       ![image](https://github.com/user-attachments/assets/89f14bd0-05b6-4efc-be54-02b2ccfe811c)

       ![image](https://github.com/user-attachments/assets/a8f947ee-5721-4810-8592-7a70b510832e)

       ![image](https://github.com/user-attachments/assets/a9b48028-9866-4b0b-94ae-6943059eb15f)

       Below is the screenshot of the offsite backup server, after the backup scripts were run from individual servers.

       ![image](https://github.com/user-attachments/assets/3037f39b-0e10-4635-800b-eb9d7ae2bc50)

       The files were backed up on the offsite backup server.






