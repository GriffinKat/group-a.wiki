# A malicious script located on the Apps server that is taking up diskspace   
  
![image](https://github.com/user-attachments/assets/a2192ecd-f6fa-4734-bbc6-1f3a3d77c53e)

## Step 1: Locate the malicious script running on the Apps server  
 
  
### It is located in  
  
/usr/local/bin/tmp  
  
![{15898EFF-F1F0-49EE-A20D-88B42C6F27C5}](https://github.com/user-attachments/assets/6d0a3f41-059a-4906-9eb5-a567c7439524)  
 
### Here we can see the script  
  
![{174498D7-78E6-4637-A9C5-03678FB17322}](https://github.com/user-attachments/assets/8d53fbee-58a1-4916-8ecd-2b1ae3ea970e)  
  
`stat /usr/local/bin/tmp/sim_disk_attack.sh`  
  
### This command verifies that it is running  
It has a process ID of 557544 showing it is active  
  
![{048CA846-E0E8-4D13-A227-F9C8AB6E1FFD}](https://github.com/user-attachments/assets/e6254143-de48-4558-9f00-7aadd74c698e)  
  
<br>
<br>

## Step 2: Stop the malicious script running  
  
### Run the command 

`sudo kill -9 557544`    
  
The -9 denotes forcefully killing a process  
  
557544 is the process ID of the script we want to stop running  
  
![{5B3B7AAC-6281-4778-AE7F-3C323BC52BFA}](https://github.com/user-attachments/assets/91efdb9c-07d7-4040-bd55-3c8c8715d176)  
  
### The script is designed to re-start automatically  
  
As shown by running  
  
`pgrep -a -f sim_disk_attack.sh`  
  
![{A7026CCA-2D04-45DE-8997-59BB721A79F6}](https://github.com/user-attachments/assets/be20309c-9433-4cfb-b622-ff838515a038)  
  
The script now has a new process ID even after killing its old one  
  
This command reveals that it is running as a service
  
`sudo grep -r sim_disk_attack /etc/systemd/system/`  
    
  
![{22F252CC-3F9A-44D9-913B-B3A011C73B55}](https://github.com/user-attachments/assets/34184f39-0116-42b0-854a-1c3999a37fe4)  
  
### Stop the service using the command   
  
`sudo systemctl stop simdiskattack.service`  
  
![{495CBCDA-BD67-4CF5-98FA-F69A999AB96D}](https://github.com/user-attachments/assets/c22b5589-2f54-4cc0-9a49-bf8d8797185b)  
  
### Disable the service using the command  
  
`sudo systemctl disable simdiskattack.service`  
  
![{AC37CABF-6F5B-4BB7-8E2C-DE25ADCDEC5D}](https://github.com/user-attachments/assets/185d99ee-7de0-40a5-8d88-7348b9525381)  
  
<br>
<br> 

## Step 3: Removing the service file  
  
### Run these commands to remove the service file  
  
`sudo rm /etc/systemd/system/simdiskattack.service`  
  
`sudo systemctl daemon-reload`  
  
`sudo systemctl mask simdiskattack.service`  

![{05814320-6E4A-4DF7-9123-D7F762357AC4}](https://github.com/user-attachments/assets/9d739c94-a831-42f7-8500-b1a8ebd8f2c6)  
  
![{2F1A78EF-C801-4E2B-BB5A-AE103DBA30A0}](https://github.com/user-attachments/assets/1193f068-a5b2-4929-98da-625dc10885b7)  
  
<br>
<br> 

## Step 4: Deleting the Scripts  

### Run these commands to delete both scripts  
  
`sudo rm -f /usr/local/bin/sim_disk_attack.sh`  
  
`sudo rm -f /usr/local/bin/tmp/sim_disk_attack.sh`  
  
![{4C9A80D6-1C65-41CB-B8BD-474DFD6C9AE2}](https://github.com/user-attachments/assets/c80fc4c4-ef79-4ffe-9d76-63925a5e8b5e)  
  
![{2C623834-D4E1-4239-A0ED-63FE535BE159}](https://github.com/user-attachments/assets/2ced8499-a057-4b95-a784-83c4840c7fa6)  
<br>

  
### This command removes the directory the script was in  
  
`sudo rmdir /usr/local/bin/tmp`  
  
![{5DF399E4-E604-4B90-A437-3692A5D20C81}](https://github.com/user-attachments/assets/bbddbdf5-63c8-4667-bc4e-00c6d902e5fc)  
  
<br>
<br> 
  
## Step 5: Removing Diskbom  
  
The diskbom directory also needs to be removed as it is filling the diskspace  
  
### This command will delete it  
  
`sudo rm -rf /var/tmp/diskbom/`  
  
![{3DC18276-4DA3-4AEA-AE39-61E6CFBD3C0B}](https://github.com/user-attachments/assets/25876ea8-9666-403d-b024-6a5b5b53b961)  
  
Disk Space Check is now displayed as 'OK' in Nagios  
  
![{1A2750A3-0EFD-4EAF-8822-0532EB6DFB5E}](https://github.com/user-attachments/assets/e3ae9446-341e-493e-8bdb-6167a195cbc5)  



<br>
<br>

# OwnCloud redirection from login  
  
The ownCloud configuration has been altered to redirect users to the default Apache2 page and it showing a critical error in Nagios  
  
![image](https://github.com/user-attachments/assets/cc70c820-c4e4-48d8-9171-3f39c67f7640)  
  
  
![image](https://github.com/user-attachments/assets/c1d4e169-0983-46a7-8e7d-a44dfd4b2e7c)  
  
### Troubleshooting  
  
The owncloud.conf file appears to be altered  
  
`sudo nano /etc/apache2/sites-available/owncloud.conf`  
  
![{83CBA536-203A-490E-BC0F-393CD05191A9}](https://github.com/user-attachments/assets/335dcaf2-7ea7-4f1a-a627-d09f0ebe4d58)  
  
The port number of the virtual host has been changed to 443, it should be 80  
  
![{D598E5AB-54A5-4E63-9CF8-DD17B255737E}](https://github.com/user-attachments/assets/8112f6b8-83fd-43e4-96fb-bde770e9ba80)  
  
After this has been remedied restart the service  
  
`sudo systemctl restart apache2.service `  
  
This has not fixed the issue  
  
Looking at the logs shows there are permission issues with the config file  
  
![image](https://github.com/user-attachments/assets/00d475f9-401e-4442-9047-d5f285db1c88)

An attempt to change the permissions of this file was not successful  
  
![image](https://github.com/user-attachments/assets/e00dee93-8b82-47ee-b536-d53f765a8476)  
  
The file appears to be immutable, this can be changed with the command  
  
`chattr -i /var/www/owncloud/config/config.php`  
  
The file permissions can now be changed and the system restarted 
  
![{963C6179-8CBE-44D0-987E-AB81EF76AE2B}](https://github.com/user-attachments/assets/1f33138e-ed9d-47ec-a967-32c6d35c358c)  
  
OwnCloud is now accessible  
  
![image](https://github.com/user-attachments/assets/87b4d71e-7581-4f0c-9ec6-b12a26fbbe71)  
  

Nagios is showing the service status as 'OK'  
  
![{5E7E130A-CD5D-4EB1-BC45-FFD92EC907C8}](https://github.com/user-attachments/assets/066bc4be-b035-4c9e-b572-775233f0bde3)  
   
Ticket Reference  
  
https://rt.dataraster.com/Ticket/Display.html?id=345&results=d3285ed05718aaa80f48585d83af00eb  
  



