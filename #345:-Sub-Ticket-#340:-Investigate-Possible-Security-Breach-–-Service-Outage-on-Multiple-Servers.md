# A malicious script has been found on the Apps server that needs to be removed  
  

### Step 1: Locate a malicious script running on the Apps server  
 
  
It is located in  
  
/usr/local/bin/tmp  
  
![{15898EFF-F1F0-49EE-A20D-88B42C6F27C5}](https://github.com/user-attachments/assets/6d0a3f41-059a-4906-9eb5-a567c7439524)  
 
Here we can see the script  
  
![{174498D7-78E6-4637-A9C5-03678FB17322}](https://github.com/user-attachments/assets/8d53fbee-58a1-4916-8ecd-2b1ae3ea970e)  
  
stat /usr/local/bin/tmp/sim_disk_attack.sh  
  
This command verifies that it is running as it has a process ID of 557544 showing it is active  
  
![{048CA846-E0E8-4D13-A227-F9C8AB6E1FFD}](https://github.com/user-attachments/assets/e6254143-de48-4558-9f00-7aadd74c698e)  
  
Step 2: Stop the malicious script running  
  
Run the command 

sudo kill -9 557544  
  
The -9 denotes Forcefully killing a process  
557544 is the process ID of the script we want to stop running  
  
![{5B3B7AAC-6281-4778-AE7F-3C323BC52BFA}](https://github.com/user-attachments/assets/91efdb9c-07d7-4040-bd55-3c8c8715d176)  
  
### The script is designed to re-start automatically  
  
As shown by running  
  
`pgrep -a -f sim_disk_attack.sh`  
  
![{A7026CCA-2D04-45DE-8997-59BB721A79F6}](https://github.com/user-attachments/assets/be20309c-9433-4cfb-b622-ff838515a038)  
  
The script now has a new process ID even after killing it's old one  
  
The command  
  
`sudo grep -r sim_disk_attack /etc/systemd/system/`  
  
Reveals that it is running as a service  
  
![{22F252CC-3F9A-44D9-913B-B3A011C73B55}](https://github.com/user-attachments/assets/34184f39-0116-42b0-854a-1c3999a37fe4)  
  
Stop the service using the command   
  
`sudo systemctl stop simdiskattack.service`  
  
![{495CBCDA-BD67-4CF5-98FA-F69A999AB96D}](https://github.com/user-attachments/assets/c22b5589-2f54-4cc0-9a49-bf8d8797185b)  
  
Disable the service using the command  
  
`sudo systemctl disable simdiskattack.service`  
  
![{AC37CABF-6F5B-4BB7-8E2C-DE25ADCDEC5D}](https://github.com/user-attachments/assets/185d99ee-7de0-40a5-8d88-7348b9525381)  
  
### Step 3: Removing the service file  
  
Run the commands   
  
`sudo rm /etc/systemd/system/simdiskattack.service`  

![{05814320-6E4A-4DF7-9123-D7F762357AC4}](https://github.com/user-attachments/assets/9d739c94-a831-42f7-8500-b1a8ebd8f2c6)  
  
`sudo systemctl daemon-reload`  
  
`sudo systemctl mask simdiskattack.service`  
  
![{2F1A78EF-C801-4E2B-BB5A-AE103DBA30A0}](https://github.com/user-attachments/assets/1193f068-a5b2-4929-98da-625dc10885b7)  
  
### Step 4: Deleting the Scripts  

Run these commands to delete both scripts  
  
`sudo rm -f /usr/local/bin/sim_disk_attack.sh`  
  
![{4C9A80D6-1C65-41CB-B8BD-474DFD6C9AE2}](https://github.com/user-attachments/assets/c80fc4c4-ef79-4ffe-9d76-63925a5e8b5e)  
  
`sudo rm -f /usr/local/bin/tmp/sim_disk_attack.sh`  
  
![{2C623834-D4E1-4239-A0ED-63FE535BE159}](https://github.com/user-attachments/assets/2ced8499-a057-4b95-a784-83c4840c7fa6)  
  
This command removes the directory the script was in  
  
`sudo rmdir /usr/local/bin/tmp`  
  
![{5DF399E4-E604-4B90-A437-3692A5D20C81}](https://github.com/user-attachments/assets/bbddbdf5-63c8-4667-bc4e-00c6d902e5fc)  
  
### Step 5: Removing Diskbomb  
  
The diskbomb directory also needs to be removed as it is filling the diskspace  
  
This command will delete it  
  
`sudo rm -rf /var/tmp/diskbomb/`  
  
![{44AA8A9D-3ADE-4A94-BFB6-4AB77FAC6267}](https://github.com/user-attachments/assets/cde36918-62ff-49a4-bad2-f93e6847dcae)  
  




