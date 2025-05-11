# Disaster Recovery Plan 
  
  
### What is on each server   
### What have we decided to backup  
  
  
   
  
## Types  
Incremental   
Differential   
  
## 321 rule  
3 copies of data   
2 different media   
1 stored off-site   
   
scp github  
   
What are we backing up  
  
## Service  
Nagios  
NTP  
Puppet  
Puppet server  
Any new ones (Prometheus, node_exporter)  

How do you back them up  
Database shadow  

### Best time to backup?  
  
Once every hour?  
Server - Full backup  
Data - Incremental  
  
Where Github offsite  
Backup server  
Pen drive  
  
How to restore  
Rsynch  
scp  
Robocopy  
Own cloud  
Cron scripts  
  
Change the IP if we get given a new VM  
Create documentation for backup and recovery of Nagios, Puppet etc  
  

  


