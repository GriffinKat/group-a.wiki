# Documentation of setting up the database and backup server as a puppet agents 

We created a Puppetmaster server to configure the other servers with the same configurations across the board. 
I created two Puppetagents (DB-a and the Backup Server which means they receive their configurations from the Puppetmaster 
Using Lab 2.2 [Lab2.2_Puppet_Initial_Setup.docx](https://otagopoly-my.sharepoint.com/:w:/g/personal/cosgbf1_student_op_ac_nz/EauvI51YuRlFiKFBWNb4H24BZxy-09eASkWO3CIZs9KysQ?e=ORqRZu)  
Here is a link to a word doc of this documentation (Basically what is in this wiki page, in a word doc)  
https://otagopoly-my.sharepoint.com/:w:/g/personal/cosgbf1_student_op_ac_nz/EeWu7npMdvZBgHXVRgDIEFgBAwvTYWBYm5Bbg915eeo3sA?e=KvKRtU
  

Updated the servers using this command  
sudo apt update && sudo apt upgrade

 
![image](https://github.com/user-attachments/assets/63bc16fc-bb86-4abf-b73e-f431c8632fa3)

Put this command in the terminal 
sudo nano /etc/hosts
  
Copy this information under localhost line 
  
10.2.0.5 mgmt-a  
10.2.0.4 db-a  
10.2.0.7 apps-a  
10.2.0.6 backup-a  
  
Test if working using this command  
Ping mgmt-a
  
## Installing and connecting an agent
Add the Puppet repository (do for only db server for now, we can do for others after getting this right): On your db server, use apt to install the puppet package and its dependencies.
  
wget https://apt.puppet.com/puppet7-release-jammy.deb  
sudo dpkg -i puppet7-release-jammy.deb  
sudo apt update  
	 
![image](https://github.com/user-attachments/assets/cd922e03-9411-4917-ab52-b3a11d182522)
  
Install the Puppet agent package:  
sudo apt install puppet-agent -y
![image](https://github.com/user-attachments/assets/bf0224e8-830e-40f2-b407-cc1bfbbe9114)
  
 
•	Configure the Puppet agent:
–	Edit the Puppet agent configuration file:  
sudo nano /etc/puppetlabs/puppet/puppet.conf
  
 
![image](https://github.com/user-attachments/assets/d24b33a3-4078-49d2-ae08-5c1a2c3753d8)
![image](https://github.com/user-attachments/assets/6881abd0-60df-48eb-ad95-28291f131269)
  
 
## Add the following lines under the [main] section:
  
server = mgmt-x  
certname =   
[main]  
certname = db-a.oe2.org.nz  
server = mgmt-a  
runinterval = 1h  
  
[main]  
certname = backup-a.oe2.org.nz  
server = mgmt-a  
runinterval = 1h  


## Start and enable the Puppet agent:   
sudo systemctl start puppet   
sudo systemctl enable puppet   
## Verify the Puppet agent is running:   
sudo systemctl status puppet  

![image](https://github.com/user-attachments/assets/32e19b15-3a53-4d70-a403-e55f5670b7c1)

Verify a connection with the Puppetmaster  
  
sudo puppet agent --server=mgmt-a --no-daemonize --verbose --onetime  


![image](https://github.com/user-attachments/assets/0765d283-b67a-44d8-8b9b-c243532b4978)

