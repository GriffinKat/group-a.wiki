### Nagios NRPE server service can stop causing issues, we want a way to fix this automatically. We can do this with Nagios event handlers   
  
First we will create a script in the NRPE puppet module of the mgmt server in the files folder  
  
`sudo touch restart_nrpe.sh ` 
  
and make it executable  
  
`chmod a+x restart_nrpe.sh`  
  
![image](https://github.com/user-attachments/assets/61d3fe12-25ba-488f-8ff3-9944c063cc4e)  
  
### We will then add this code to the script which checks if nrpe is running and if not restarts it  
  
#!/bin/bash

status=$(systemctl is-active nagios-nrpe-server)

if [ "$status" = "active" ]; then  
    echo "NRPE service is running."  
else  
    echo "NRPE service is NOT running. Status: $status"  
    sudo systemctl restart nagios-nrpe-server.service  
fi  
  
 
  
![image](https://github.com/user-attachments/assets/31d6485d-a882-4afe-a8cb-7fb02f36e3ac)  
  
We will then edit this file in /etc/puppetlabs/code/modules/nrpe/files/nrpe.cfg  
  
Adding this line at the end  
  
`command[restart_nrpe]=/usr/local/bin/restart_nrpe.sh`  
  
![image](https://github.com/user-attachments/assets/9922f7a0-f8b8-4e70-af89-7fa80699b180)
  
Add this code to the config.pp file of the nrpe module  
 
class nrpe_restart::config {   
file { '/usr/local/bin/restart_nrpe.sh':  
  ensure  => file,  
  owner   => 'nagios',  
  group   => 'nagios',  
  mode    => '0755',  
  source  => 'puppet:///modules/nrpe/restart_nrpe.sh',  
 }  
}  

![image](https://github.com/user-attachments/assets/3d0f8ae1-6408-485f-bebc-c73eb23dd850)  
  
### Create a Nagios event handler  
  
In the /etc/puppetlabs/code/modules/nagios/manifests folder edit the config.pp

`sudo nano config.pp`  
  

Add this code  
  
define service {  
    use                     generic-service  
    host_name               db-a,apps-a,backup-a  
    service_description     NRPE Daemon Process  
    check_command           check_nrpe  
    event_handler           restart-nrpe-handler  
}  
  
![image](https://github.com/user-attachments/assets/73808f5d-4661-49f5-ba6c-5e464f4eecb8)  
  
  
also on the mgmt-a in the 
/etc/nagios4/objects/commands.cfg

  
you have to define a command for the event handler
  
define command {  
    command_name    restart-nrpe-handler  
    command_line    /usr/lib/nagios/plugins/check_nrpe -H $HOSTADDRESS$ -c restart_nrpe  
}  
  
