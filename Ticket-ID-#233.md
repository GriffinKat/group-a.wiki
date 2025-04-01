# Troubleshooting Nagios Checks
## Lab 7.1

The Mariadb check is currently failing in Nagios  
   
![image](https://github.com/user-attachments/assets/fbbcbc97-791c-4c93-9fed-e2df2a8a9011)

To remedy this there are some changes that need to happen in The Puppetmodule  

`/etc/puppetlabs/code/modules/nagios/manifests` 
`sudo nano config.pp `  

![image](https://github.com/user-attachments/assets/5c900bbb-fc47-4437-9354-55aea0433581)
  
sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-a --no-daemonize --verbose --onetime  
  
Restart the Nagios service  
  
`sudo systemctl restart nagios4`  

After completing the lab a new error has emerged concerning the password  
  
![image](https://github.com/user-attachments/assets/602a90b1-b7bb-4845-8cfb-04ed289a5a26)  
  
To fix this, issue these commands on the mgmt server  
When you make any changes to your puppet config file you have to write to these files  
  
sudo /opt/puppetlabs/bin/puppet agent --test  

  
  
`sudo systemctl restart nagios4.service`  
