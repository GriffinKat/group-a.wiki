# Set Up Nagios Monitoring Using Puppet Module

Create this file structure on the mgmt server   

![image](https://github.com/user-attachments/assets/d7c87cb8-a6aa-42c1-b50a-c3afbf1e1dca)


![image](https://github.com/user-attachments/assets/4af44bac-f1f8-49c1-85ab-c2aec7dd504d)

Using these commands  
  
`sudo mkdir nagios  `  
`cd nagios  `  
`sudo mkdir manifests  `  
`sudo mkdir files  `  
`sudo mkdir templates  `  
`cd manifests/  `  
`sudo touch {init.pp,install.pp,config.pp,service.pp}  ` 
  

## Create a nagios group and a nagios user in /nagios/manifests/install.pp  
   
![image](https://github.com/user-attachments/assets/f3550afe-472b-4e06-8c18-9a301c7510ff)

class nagios::install {
        package { "nagios4":
                ensure => present,
                require => User["nagios"],
        }

        user { "nagios":
                ensure => present,
                comment => "Nagios user",
                gid => "nagios",
                shell => "/bin/false",
                require => Group["nagios"],
        }

        group { "nagios":
                ensure => present,
        }

        exec { 'install-puppet-nagios-plugin':
                command => '/opt/puppetlabs/bin/puppet module install puppetlabs-nagios_core>
                creates => '/etc/puppetlabs/code/environments/production/modules/nagios_core>
                require => Package['nagios4']
        }
}
  
class nagios::install {   
package {   
"nagios4": ensure => present,   
require => User["nagios"],  
}  
   
user {   
"nagios": ensure => present,   
comment => "Nagios user",   
gid => "nagios",   
shell => "/bin/false",   
require => Group["nagios"],  
}  
group { "nagios": ensure => present,  
}  
}  
  
### Check each class is correct after creation so if there are errors, it is apparent where  
  
## Create the main nagios class in the init.pp files in manifests  
   
`sudo nano init.pp`   

In init.pp put this code 
  
class nagios4 {  
include nagios4::install  
}  
  
Check if the Class is configured correctly by going to 

`cd /etc/puppetlabs/code/environments/production/manifests`
`sudo nano site.pp  `  
  
And adding nagios to the db-a node 

  
Run the puppetagent on the db-a server by running  

`sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-a --no-daemonize --verbose --onetime`
  


![image](https://github.com/user-attachments/assets/f6f30a71-28e5-441a-b8e7-44a37a761e66)

Check the status using  

`sudo systemctl status nagios4`  

On my first attempt I had nagios in the incorrect node, THUS the red  
  
![image](https://github.com/user-attachments/assets/4e82365f-7b01-4d4d-993e-765aaf9fe833)

![image](https://github.com/user-attachments/assets/54f861d1-20e5-4335-a519-7d2489989285)

