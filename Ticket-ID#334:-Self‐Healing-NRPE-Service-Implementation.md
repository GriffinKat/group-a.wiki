The nagios-nrpe-server service on a monitored node may unexpectedly stop, causing monitoring failures.
Instead of relying on manual fixes, your task is to simulate a self-healing mechanism using Nagios event handlers to automatically detect the failure and restart the service  
  
We need to create an event handler script named restart_nrpe.sh and configure Nagios to trigger the script when NRPE becomes critical.  
  
Stopping the service should trigger an auto restart by Nagios  
  
We should verify this process works using the Nagios web UI and system logs  
  
  
I am creating the script called restart_nrpe.sh in the plugins folder, then check_nrpe can be used to execute it remotely on our database and app servers   
  
`/usr/lib/nagios/plugins/restart_nrpe.sh`  
  
I will use 
  
`chmod a+x restart_nrpe.sh`  
  
To make it executable  
  
![{711D7612-4889-4FD6-9666-F07FAC776B42}](https://github.com/user-attachments/assets/87d4c4fc-3dac-4eca-9f96-35f1e6f2a80a)  
  
In order to see if the service is running I add this to the script  
  
status=$(systemctl is-active nagios-nrpe-server)
   
`if [ "$status" = "active" ]; then  `  
    `echo "NRPE service is running."  `  
`else  `  
    `echo "NRPE service is NOT running. Status: $status"  `  
`fi  `  
  
![{412FEB30-642C-4817-9E6C-27BB76E6701A}](https://github.com/user-attachments/assets/d039d87d-ab38-4583-8a2a-63aa07c73822)  
  
  
Creating a unit file in the home directory of the mgmt server  
  
`sudo nano restart_nrpe.service`  
  
  
![{190E901A-172B-4538-8E33-6E072555A49C}](https://github.com/user-attachments/assets/e8c0a3db-36cb-4e4e-8ad9-78c3ce0b1ce4)  
  





