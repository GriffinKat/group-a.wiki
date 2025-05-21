The nagios-nrpe-server service on a monitored node may unexpectedly stop, causing monitoring failures.
Instead of relying on manual fixes, your task is to simulate a self-healing mechanism using Nagios event handlers to automatically detect the failure and restart the service  
  
We need to create an event handler script named restart_nrpe.sh and configure Nagios to trigger the script when NRPE becomes critical.  
  
Stopping the service should trigger an auto restart by Nagios  
  
We should verify this process works using the Nagios web UI and system logs  
  
  
I am creating the script in   
  
`/etc/puppetlabs/code/modules/nagios/manifests`  
  
I will use 
  
`chmod a+x restart_nrpe.sh`  
  
To make it executable  
  
![{4F09A393-8F1B-4416-A78B-AB261E6856A7}](https://github.com/user-attachments/assets/bf307723-91a8-4257-b945-d1c034ed2c1e)  
  
In order to see if the service is running I add this to the script  
  
status=$(systemctl is-active nagios-nrpe-server)
   
`if [ "$status" = "active" ]; then  `  
    `echo "NRPE service is running."  `  
`else  `  
    `echo "NRPE service is NOT running. Status: $status"  `  
`fi  `  
  
![{1E807354-AC4B-4DB8-87F0-5CCBCDC6EF6F}](https://github.com/user-attachments/assets/472c0705-255f-4357-873f-4402f26cc67a)  
  
When we run the script now we get the result  
  
![{C3C14EC2-145E-4B95-9F3C-0A333F467F2A}](https://github.com/user-attachments/assets/4a85eb79-7955-406a-bce8-7ff75cbf487a)  
  



