# Configure Time Synchronization Across Servers Using Puppet

Create a Puppet module structure in the /etc/puppetlabs/code/modules directory like this 

![image](https://github.com/user-attachments/assets/2ca2e14d-159a-4c58-a05f-c8ec65ad59ac)

Using these commands

`cd /etc/puppetlabs/code/modules`   
This moves you into the modules directory 

`sudo mkdir ntp_service`  
This creates the ntp_service directory 

Here is one I prepared earlier 

![image](https://github.com/user-attachments/assets/de486972-b89c-4214-8849-044e8e0f577c)

Change into the ntp_service directory   
`cd ntp_service  `

Then create the subdirectories 'manifests, files and templates' using these commands

`sudo mkdir manifests`  
`sudo mkdir files`  
`sudo mkdir templates`  

![image](https://github.com/user-attachments/assets/51e4f7f0-f598-48c6-8b20-b246e68ddebb)

Change into the manifests directory 

`cd manifests `

![image](https://github.com/user-attachments/assets/63373fc7-ccf2-43dc-846c-52b62582dd14)

Create the init.pp files using 

sudo touch init.pp

Then edit the file using 

sudo nano init.pp

![image](https://github.com/user-attachments/assets/89b0ee16-6731-4280-ab47-9169c6d5f10b)

In the init.pp file put this code 


  
class ntp_service {  
        include ntp_service::install, ntp_service::config, ntp_service::service  
}  
  
class ntp_service::install {  
        package { "ntp":  
                ensure => present,  
        }  
}  
  
class ntp_service::config {  
        if $hostname == "mgmt-a" {  
                $restrict = "restrict 10.25.0.0 mask 255.255.0.0 nomodify notrap"  
                $server = "server 127.127.1.0"  
                $fudge = "127.127.1.0 stratum 10"  
        } else {  
                $restrict = ""  
                $server = "server mgmt-a prefer"  
                $fudge = ""  
        }  
        file { "/etc/ntp.conf":  
                ensure => present,  
                owner   => "root",  
                group   => "root",  
                mode    => "0444",  
                content => template("ntp_service/ntp.conf.erb"),  
        }    
}  
  
class ntp_service::service {  
        service { "ntp":  
                ensure => running,  
                enable => true,  
        }  
}  
  
![image](https://github.com/user-attachments/assets/06c19b4c-4781-40e2-a12d-e891ff5bbf05)

Initially I forgot to edit the line in the file from 'mgmt-x' to 'mgmt a'  
  

I attempted to check the status of ntp but the service could not be found, I needed to restart the puppetserver using this command 

`sudo systemctl restart puppetserver`  

Then I could check the status of ntp

`sudo systemctl status ntp`  
`sudo  /opt/puppetlabs/bin/puppet agent --test`

![image](https://github.com/user-attachments/assets/139af8e2-7127-493d-9dec-eeae79bf1885)

After that, this command worked to check the status of ntp on the server and the clients 

`sudo systemctl status ntp`  

![image](https://github.com/user-attachments/assets/81b8b9e7-935e-4453-8417-c0b928b265c3)

Then with the command 

`ntpq -p`

![image](https://github.com/user-attachments/assets/a1110f80-26aa-4bce-aa53-57f1c978accd)

We can check the synchronization  

When initially attempting to check the synchronization I encountered an error, the ntpstat command was not found I needed to install it.  
  
To do this I entered the command 

`sudo apt install ntpstat`  

![image](https://github.com/user-attachments/assets/00c0827a-881d-4b00-ae21-f75e57f54e94)

I needed to restart the dbus service, on this screen I hit 'Tab' to get to 'OK' and hit enter 
![image](https://github.com/user-attachments/assets/d4a53e71-cb6e-4202-ab57-33d653289cf9)

Then the command 

`ntpstat`

Was able to show the puppets were synchronized with the mgmt server 
  
![image](https://github.com/user-attachments/assets/23dbf1c6-e8bf-4467-b4d6-2847683ff4fc)

This configuration is continued in Wiki page 'Ticket #195'























