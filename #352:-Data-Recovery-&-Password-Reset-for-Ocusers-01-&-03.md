# Overview:  
  
Two owncloud users, ocuser01 and ocuser03, have reported data loss and password issues  
The task is to reset their passwords and recover their data using the automated backup system  
Data to be recovered was uploaded between 30th May and 3rd July  
  
<br> 
  
### Step 1.  Find the users original passwords  
  
Using this documentation I was able to find the server and directory the passwords were stored in  
  
![image](https://github.com/user-attachments/assets/107d1f25-8a66-45d2-a606-66102ef2bbdf)   
Link to documentation: https://github.com/GriffinKat/group-a/wiki/Ticket-ID-%23329-Puppet%E2%80%90Managed-OwnCloud-User-Creation-for-Client-Onboarding 
  
<br> 
  
Screenshot of file:  
  
![image](https://github.com/user-attachments/assets/ab9dedce-7c53-48f2-9cc9-4253cbb82b74)
  
<br>
  
### Step 2. Reset passwords  
  
Using this command I was able to reset the passwords of the affected users  
  
`sudo -u www-data php /var/www/owncloud/occ user:resetpassword ocuser01`
  
![image](https://github.com/user-attachments/assets/47254b4a-b574-4261-b8bc-8f5763f129a2)
  
<br> 
  
### Step 3. Ensure users can log in and access their home directories post-reset
  
Verified users can login here  
  
http://group-a.op-bit.nz/owncloud

![image](https://github.com/user-attachments/assets/9f6ca66d-47fc-4836-a568-9e6be20c3eae)  
  
![image](https://github.com/user-attachments/assets/5daed71b-dea0-46b3-9b4a-22f0732cea17)  
  
![image](https://github.com/user-attachments/assets/a2f8643a-5e27-4661-9087-a22be3b7ff8e)  
   
![image](https://github.com/user-attachments/assets/b220109e-21f2-4eb5-8c69-92e71e30e4c3)  
  
<br> 
<br>  
    
# Recover Data for Affected Users  
  
ocuser01's files prior to recovery  
  
![image](https://github.com/user-attachments/assets/1d40caad-1835-43e2-9e9d-37d9eb7f7c71)
  
ocuser03's files prior to recovery  
  
![image](https://github.com/user-attachments/assets/bb862a05-8f36-4639-a106-f95a75d24fd9)
  
On the apps server  

`sudo mkdir -p /var/www/owncloud/data/ocuser01`  
  
`sudo chown -R www-data:www-data /var/www/owncloud/data/ocuser01`  
  
`sudo chmod 750 /var/www/owncloud/data/ocuser01`  
  
This command restores User1's data to its own directory so we don't write over whats already there  
  
`sudo rsync -avz -e "ssh -i /etc/backup/.ssh/id_rsa" \`
`group-a@20.40.64.18:/home/group-a/storage/app/owncloud/data/ocuser01/ \`
`/var/www/owncloud/ocuser01_data/`  
  
![image](https://github.com/user-attachments/assets/89cad5b7-c172-48eb-a571-9707b80ff67b)
  
`sudo rsync -avz -e "ssh -i /etc/backup/.ssh/id_rsa" \`
`group-a@20.40.64.18:/home/group-a/storage/app/owncloud/data/ocuser03/ \`
`/var/www/owncloud/ocuser03_data/`    
  
![image](https://github.com/user-attachments/assets/8b7fdcb2-7f99-4ae8-bbff-8864e3a73762)

  
![image](https://github.com/user-attachments/assets/828e7cf4-7a9c-4b8f-889e-ee37423412d6)  
  





### Tools and Systems Used

### Challenges faced  
  
Accidentally copied the entire ownCloud directory into ocuser1's directory and had to delete it  
  
![image](https://github.com/user-attachments/assets/601441b8-7db5-4c4a-91bb-86c405cb1b7a)


### Lessons learned: Proof read, there were a lot of mistakes and omissions upon each read through  
  


  

  
  


  
