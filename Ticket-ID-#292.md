Backup and recovery plan 

1.  Catalog of critical data on each server   
  

Management Server Critical Data  
    
![image](https://github.com/user-attachments/assets/6280f9db-494f-4b2d-a5e6-fe8aabe9259c)
  
Application Server Critical Data  
  
![image](https://github.com/user-attachments/assets/4fd5ad0b-21c1-46b6-9e8c-ad1ceee564fb)  
  
Database Server Critical Data  
  
![image](https://github.com/user-attachments/assets/efc63fe4-cb07-4164-94e6-2e17a1ee747b)  
  
Backup Server Critical Data  
  
![image](https://github.com/user-attachments/assets/b78af332-7605-4e6b-bb56-961d3d2dfe15)  
  
  
  
We will use MySQL dump to backup the database for Mariadb and ownCloud  
  
Backup and Recovery Plan - Documentation Structure Outline  
  
1. Introduction  
  
The Purpose of our backup and recovery plan is to have very clear instructions on what to do when our server is wiped so we can quickly restore all of the configuration files, databases and system level files  
  
  
Overview of critical infrastructure and services  
  
Puppetmaster  this is on the mgmt server  
Puppetagent  this is on the bckup, db and app server 

  
2. Backup Strategy  
  
Backup methods (rsync, SSH, cron, Puppet)  
  
Rsync can be used to backup all of our servers and applications  


  

  
https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories  
  
Tools used  
  
  
3. Backup Matrix by Server  
  
mgmt-x (Puppet Master)  
app-x (ownCloud/Web Server)  
db-x (Database Server)  
backup-x (Backup Node)  
  
  
4. Backup Schedule  
  
Cron job examples per server  
  
  
5. Data Retention Policy  
  
How long different backup types are kept  
Justification (e.g., space, importance)  
  
How to backup each server to remote VM  

  
Management  
  
Puppet  
  
`rsync -a /etc/puppetlabs/ group-a@20.40.64.18:/etc/puppetlabs/`  
  
Nagios  
  
`rsync -a /etc/nagios4/ group-a@20.40.64.18:/etc/nagios4/`  
  
`rsync -a /etc/nagios-plugins/ group-a@20.40.64.18:/etc/nagios-plugins/`  
  
`rsync -a /usr/lib/nagios/plugins/ group-a@20.40.64.18:/usr/lib/nagios/plugins/`  
  
NTP  
  
`rsync -a /etc/ntp.conf group-a@20.40.64.18:/etc/ntp.conf`  
  
Firewall  
  
`rsync -a /etc/ufw/ group-a@20.40.64.18:/etc/ufw/`  
  
System Config  
    
`rsync -a /etc/hosts group-a@20.40.64.18:/etc/hosts`  
  
`rsync -a /etc/hostname group-a@20.40.64.18:/etc/hostname`  
  
  
Application Server  
  
ownCloud  
  
`rsync -a /var/www/owncloud/ group-a@20.40.64.18:/var/www/owncloud/`  
  
Apache  
  
`rsync -a /etc/apache2/ group-a@20.40.64.18:/etc/apache2/`  
  
PHP  
  
`rsync -a /etc/php/7.4/ group-a@20.40.64.18:/etc/php/7.4/`  
  
Puppet Agent  
  
`rsync -a /etc/puppetlabs/ group-a@20.40.64.18:/etc/puppetlabs/`  
  
NRPE  
  
`rsync -a /etc/nagios/nrpe.cfg group-a@20.40.64.18:/etc/nagios/nrpe.cfg`  
  
`rsync -a /usr/lib/nagios/plugins/ group-a@20.40.64.18:/usr/lib/nagios/plugins/`  
  
Firewall  
  
`rsync -a /etc/ufw/ group-a@20.40.64.18:/etc/ufw/`  
  
System Config  
  
`rsync -a /etc/hosts group-a@20.40.64.18:/etc/hosts`  
  
`rsync -a /etc/hostname group-a@20.40.64.18:/etc/hostname`  
  
  
Database Server  
  
  
MariaDB Config  
  
`rsync -a /etc/mysql/ group-a@20.40.64.18:/etc/mysql/`  
  
`rsync -a 50-server.cnf group-a@20.40.64.18:50-server.cnf`  
  
Puppet Agent Config  
  
`rsync -a /etc/puppetlabs/ group-a@20.40.64.18:/etc/puppetlabs/`  
  
NRPE Config  
  
`rsync -a /etc/nagios/nrpe.cfg group-a@20.40.64.18:/etc/nagios/nrpe.cfg`  
  
`rsync -a /usr/lib/nagios/plugins/ group-a@20.40.64.18:/usr/lib/nagios/plugins/`  
  
`rsync -a /etc/nagios-plugins group-a@20.40.64.18:/etc/nagios-plugins`  
  
Firewall Rules  
  
`rsync -a /etc/ufw/ group-a@20.40.64.18:/etc/ufw/`  
  
System Config  
  
`rsync -a /etc/hosts group-a@20.40.64.18:/etc/hosts`   
  
`rsync -a /etc/hostname group-a@20.40.64.18:/etc/hostname`  
  
  
Backup Server   
  
Prometheus  
  
`rsync -a /usr/local/bin/prometheus/ group-a@20.40.64.18:/usr/local/bin/prometheus/`  
  
`rsync -a prometheus.yml group-a@20.40.64.18:prometheus.yml`  
  
`rsync -a /etc/systemd/system/prometheus.service group-a@20.40.64.18:/etc/systemd/system/prometheus.service`  
  
Node Exporter  
  
`rsync -a /usr/local/bin/node_exporter/ group-a@20.40.64.18:/usr/local/bin/node_exporter/`  
  
`rsync -a /etc/systemd/system/node_exporter.service group-a@20.40.64.18:/etc/systemd/system/node_exporter.service`  
  
Puppet Agent Config  
  
`rsync -a /etc/puppetlabs/puppet/ group-a@20.40.64.18:/etc/puppetlabs/puppet/`  
  
NRPE Config   
  
`rsync -a /etc/nagios/nrpe.cfg group-a@20.40.64.18:/etc/nagios/nrpe.cfg`  
  
`rsync -a /usr/lib/nagios/plugins/ group-a@20.40.64.18:/usr/lib/nagios/plugins/`  
  
`rsync -a /etc/nagios-plugins group-a@20.40.64.18:/etc/nagios-plugins`  
  
Firewall Rules  
  
`rsync -a /etc/ufw/ group-a@20.40.64.18:/etc/ufw/`  
  
System Config  
  
`rsync -a /etc/hosts group-a@20.40.64.18:/etc/hosts`  
  
`rsync -a /etc/hostname group-a@20.40.64.18:/etc/hostname`  

6. Recovery Procedures  
  
How to restore directories and configuration files  
  

Management Server  
  
  
Puppet  
  
`rsync -a group-a@20.40.64.18:/etc/puppetlabs/ /etc/puppetlabs/`  
  
  
Nagios  
  
`rsync -a group-a@20.40.64.18:/etc/nagios4/ /etc/nagios4/`  
  
`rsync -a group-a@20.40.64.18:/etc/nagios-plugins/ /etc/nagios-plugins/`  
  
`rsync -a group-a@20.40.64.18:/usr/lib/nagios/plugins/ /usr/lib/nagios/plugins/`  
  
  
NTP  
  
`rsync -a group-a@20.40.64.18:/etc/ntp.conf /etc/ntp.conf`  
  
Firewall  
  
`rsync -a group-a@20.40.64.18:/etc/ufw/ /etc/ufw/`
  
System Config  
  
`rsync -a group-a@20.40.64.18:/etc/hosts /etc/hosts`  
  
`rsync -a group-a@20.40.64.18:/etc/hostname /etc/hostname`  
  
  
Application server  
  
  
ownCloud  
  
`rsync -a group-a@20.40.64.18:/var/www/owncloud/ /var/www/owncloud/`  
  
Apache  
  
`rsync -a group-a@20.40.64.18:/etc/apache2/ /etc/apache2/`  
  
PHP  
  
`rsync -a group-a@20.40.64.18:/etc/php/7.4/ /etc/php/7.4/`  
  
Puppet Agent  
  
`rsync -a group-a@20.40.64.18:/etc/puppetlabs/ /etc/puppetlabs/`  
  
NRPE  
  
`rsync -a group-a@20.40.64.18:/etc/nagios/nrpe.cfg /etc/nagios/nrpe.cfg`  
  
`rsync -a group-a@20.40.64.18:/usr/lib/nagios/plugins/ /usr/lib/nagios/plugins/`  
  
Firewall  

`rsync -a group-a@20.40.64.18:/etc/ufw/ /etc/ufw/`  
  
System Config  
  
`rsync -a group-a@20.40.64.18:/etc/hosts /etc/hosts`  
  
`rsync -a group-a@20.40.64.18:/etc/hostname /etc/hostname`  
  
Database  
  
`rsync -a group-a@20.40.64.18:/etc/mysql/ /etc/mysql/`  
  
`rsync -a group-a@20.40.64.18:50-server.cnf 50-server.cnf`  
  
Puppet Agent Config  
  
`rsync -a group-a@20.40.64.18:/etc/puppetlabs/ /etc/puppetlabs/`  
  
NRPE Config  
  
`rsync -a group-a@20.40.64.18:/etc/nagios/nrpe.cfg /etc/nagios/nrpe.cfg`  
  
`rsync -a group-a@20.40.64.18:/usr/lib/nagios/plugins/ /usr/lib/nagios/plugins/`  
  
`rsync -a group-a@20.40.64.18:/etc/nagios-plugins /etc/nagios-plugins`  
  
Firewall Rules  
  
`rsync -a group-a@20.40.64.18:/etc/ufw/ /etc/ufw/`  
  
System Config  
  
`rsync -a group-a@20.40.64.18:/etc/hosts /etc/hosts`  
  
`rsync -a group-a@20.40.64.18:/etc/hostname /etc/hostname`  
   
  
Backup  
  
Prometheus  
  
`rsync -a group-a@20.40.64.18:/usr/local/bin/prometheus/ /usr/local/bin/prometheus/`  
  
`rsync -a group-a@20.40.64.18:/usr/local/bin/prometheus/ /usr/local/bin/prometheus/`  
  
`rsync -a group-a@20.40.64.18:/etc/systemd/system/prometheus.service /etc/systemd/system/prometheus.service`  
  
Node Exporter  
  
`rsync -a group-a@20.40.64.18:/usr/local/bin/node_exporter/ /usr/local/bin/node_exporter/`  
  
`rsync -a group-a@20.40.64.18:/etc/systemd/system/node_exporter.service /etc/systemd/system/node_exporter.service`  
  
Puppet Agent Config  
  
`rsync -a group-a@20.40.64.18:/etc/puppetlabs/puppet/ /etc/puppetlabs/puppet/`  
  
NRPE Config  
  
`rsync -a group-a@20.40.64.18:/etc/nagios/nrpe.cfg /etc/nagios/nrpe.cfg`  
  
rsync -a group-a@20.40.64.18:/usr/lib/nagios/plugins/ /usr/lib/nagios/plugins/
  
`rsync -a group-a@20.40.64.18:/etc/nagios-plugins /etc/nagios-plugins`  
  
Firewall Rules   
  
`rsync -a group-a@20.40.64.18:/etc/ufw/ /etc/ufw/` 
  
System Config  
  
`rsync -a group-a@20.40.64.18:/etc/hosts /etc/hosts`  
  
`rsync -a group-a@20.40.64.18:/etc/hostname /etc/hostname`  


  
rsync -a username@remote_host:/home/username/dir1 place_to_sync_on_local_machine
  
How to restore databases  
How to restore system-level files  

Our team has been allocated a backup storage server with the IP Address 20.40.64.18  
  
We can use Rsync to backup directories from our VMs,   
  
  
This command pushes a local directory to a remote system  
  
`rsync -a ~/dir1 username@remote_host:destination_directory`  
  
  
This command does the opposite and pulls a directory from a remote system onto our server  
  
`rsync -a username@remote_host:/home/username/dir1 place_to_sync_on_local_machine`  
  
Like cp and similar tools, the source is always the first argument, and the destination is always the second  
  
  
We can use ownCloud to restore databases from our VMs
  
  
7. Validation Procedures  
  
How backups are verified  
  





