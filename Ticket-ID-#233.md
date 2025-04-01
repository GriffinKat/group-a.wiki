# Troubleshooting Nagios Checks
## Lab 7.1

The Mariadb check is currently failing in Nagios  
   
![image](https://github.com/user-attachments/assets/fbbcbc97-791c-4c93-9fed-e2df2a8a9011)

To remedy this there are some troubleshooting steps we can take to figure out why 
  
### 1.  
When troubleshooting, start with the simplest thing. In this instance going to the databse server and checking that it's running is the best option to start with  
  
### 2.  
Find the hostgroup to which the check applies  
![image](https://github.com/user-attachments/assets/8cfda0eb-8e5b-4554-8225-e5adfbc32769)  
![image](https://github.com/user-attachments/assets/42ca1f59-810e-4ad8-b1b9-6b74a7967a58)
![image](https://github.com/user-attachments/assets/e1f6ebd4-801c-4184-952a-01b7d7d1cb08)
![image](https://github.com/user-attachments/assets/f8bf58d3-edd3-46d0-b235-1f5deae129eb)
![image](https://github.com/user-attachments/assets/bcb3bda4-3b2b-4f19-8385-aeaaa1cdf214)
  
  
Update the check command in  
`/etc/nagios4/conf.d/ppt services.cfg`  


`/etc/puppetlabs/code/modules/nagios/manifests`   
`sudo nano config.pp `  

![image](https://github.com/user-attachments/assets/5c900bbb-fc47-4437-9354-55aea0433581)
  
sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-a --no-daemonize --verbose --onetime  
  
### Restart the Nagios service  
  
`sudo systemctl restart nagios4`  

### After completing the lab a new error has emerged concerning the password  
  
![image](https://github.com/user-attachments/assets/602a90b1-b7bb-4845-8cfb-04ed289a5a26)  
  
To fix this, restart the service  
  
`sudo /opt/puppetlabs/bin/puppet agent --test   `     

  
  
`sudo systemctl restart nagios4.service`  
