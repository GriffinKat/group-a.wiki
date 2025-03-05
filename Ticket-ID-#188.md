# Applying the module to a node 

In the management server go to 

`cd /etc/puppetlabs/code/environments/production/manifests/`



![image](https://github.com/user-attachments/assets/600be27c-5623-4a21-b448-a4653f28e6a8)
Then access the site.pp file by typing 

`sudo nano site.pp` 

In the 'DB' section of this file add the line 'include sudo'

![image](https://github.com/user-attachments/assets/7eaf9842-a947-4ad5-983b-e89d594356b2)  
  
  

## When trying to apply the module to a node with this command  

`sudo puppet agent --server=mgmt-a.foo.org.nz --no-daemonize --verbose --onetime` - don't run this

I encountered an error 

![image](https://github.com/user-attachments/assets/fce7c2f2-82f2-4914-b5be-7c79ec305dd6)


I thought this indicated that there was an error with the mgmt certificates 

`sudo puppetserver ca list`
  

![image](https://github.com/user-attachments/assets/31c56f92-1e99-4042-873e-ac707a9339a7)

To fix this I needed to regenerate the certificates on the mgmt server 

To do this I ran the commands 

`puppetserver ca clean --certname mgmt-a`  
`puppet ssl clean`  
`puppet resource service puppetserver ensure=stopped`  
`puppetserver ca generate --certname mgmt-a --ca-client`  
`puppet resource service puppetserver ensure=running`  
  
Then ran the command 

`sudo puppet agent --server=mgmt-a.foo.org.nz --no-daemonize --verbose --onetime` - don't run this

Which didn't work because the command is incorrect and should be 

`sudo puppet agent --server=mgmt-a --no-daemonize --verbose --onetime`


Add 'include sudo' to the remaining nodes in the site.pp file 

`sudo nano site.pp` to access the file

![image](https://github.com/user-attachments/assets/9117b9c5-f4ea-4a89-886c-ce22244f9dcf)

Then run 

`sudo puppet agent --server=mgmt-a  --no-daemonize --verbose --             onetime`

To apply the configuration, the result should be  

![image](https://github.com/user-attachments/assets/d4099cf4-a6ce-41a8-ab2a-b508ffb966e8)











  


