# Applying the module to a node 

In the management server go to 

`cd /etc/puppetlabs/code/environments/production/manifests/`



![image](https://github.com/user-attachments/assets/600be27c-5623-4a21-b448-a4653f28e6a8)
Then access the site.pp file by typing 

`sudo nano site.pp` 

In the 'DB' section of this file add the line 'include sudo'

![image](https://github.com/user-attachments/assets/7eaf9842-a947-4ad5-983b-e89d594356b2)  
  
  

## When trying to apply the module to a node with this command  

`sudo puppet agent --server=mgmt-a --no-daemonize --verbose --onetime`

I encountered an error 

![image](https://github.com/user-attachments/assets/fce7c2f2-82f2-4914-b5be-7c79ec305dd6)


I thought this indicated that there was an error with the mgmt certificates 

`sudo puppetserver ca list`
  

![image](https://github.com/user-attachments/assets/31c56f92-1e99-4042-873e-ac707a9339a7)

To fix this I needed to regenerate the certificates on the mgmt server 

To do this I ran the commands 

``puppetserver ca clean --certname <CERTNAME_OF_YOUR_SERVER>
  


