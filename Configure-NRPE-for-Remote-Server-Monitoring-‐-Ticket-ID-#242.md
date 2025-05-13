### Remote Nagios Checks With NRPE
1. Create a module for nrpe in the `/etc/puppetlabs/code/modules` directory with the following structure.
   
   ![image](https://github.com/user-attachments/assets/73587f58-fc0e-4659-ae32-cb4161218a4d)

2. Edit the init.pp file with the following code.

   ![image](https://github.com/user-attachments/assets/3e8093df-73ba-4a78-a8a6-64374dd8c40f)

   Similarly, edit the install.pp, service.pp and config.pp file as shown below respectively:

   ![image](https://github.com/user-attachments/assets/61d4d2bd-e868-4a86-9b93-856bcaf2feef)

   ![image](https://github.com/user-attachments/assets/bef532f2-12ee-42ef-9bfa-8d2cbc74cd5e)

   ![image](https://github.com/user-attachments/assets/64a52004-0416-40c1-9512-0866ff161926)

3. Install the NRPE server on the database server using puppet module.
   
   **Note: Make sure to comment out the config and service class in the init.pp file, as we will copy the nrpe.cfg file into the files directory of our 
   nrpe module**

   ![image](https://github.com/user-attachments/assets/b539805a-5dab-4974-bcfa-1acb7b0b2047)

   Now, run the command on the db-a server` sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-a --no-daemonize --verbose --onetime`

   ![image](https://github.com/user-attachments/assets/4db51805-df1b-49aa-bc52-da62325de9aa)

   Verify that the nagios-nrpe-server is installed.

   ![image](https://github.com/user-attachments/assets/8b2f22d7-02f5-4d18-892b-54048a3583bd)

4. Now we will copy the default nrpe.cfg file to the files folder in the nrpe module on the management server. For this, we will first copy the file to 
   the home directory of the management server and then move it to the files folder in the nrpe module, as I was getting permission denied error to copy 
   directly.

   `sudo scp /etc/nagios/nrpe.cfg group-a@mgmt-a:/home/group-a`

   ![image](https://github.com/user-attachments/assets/f550d93b-da7e-4ddc-be95-468d57160a3c)

   `sudo mv nrpe.cfg /etc/puppetlabs/code/modules/nrpe/files/`

   ![image](https://github.com/user-attachments/assets/23b80571-a679-4a59-871d-92c31079b960)

5. Edit the nrpe.cfg file in the files directory of the module.
    
   Edit the allowed hosts to accept requests from your server, e.g.:
   
   **allowed_hosts=mgmt-a**

   ![image](https://github.com/user-attachments/assets/9bf46e2a-3780-41e8-b396-40282121e7a2)


   Now we need to configure the NRPE server to perform the disk check. For security reasons, NRPE will only perform the checks it has been explicitly 
   configured to do. There are some examples ones in the nrpe.cfg file, including one that is very close to what we want. Look for the line that reads:
   
   **command[check_hda1]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /dev/hda1**

   This defines a command called check hda that checks the device /dev/hda1 and issues a warning when only 20% of it’s space remains free and a critical 
   alert when only 10% remains free. The only problem is that our systems don’t have a dev/hda1 device. We can use the df command to see what device we 
   do have mounted to provide the root filesystem and change that argument in this file. We probably want to change the command’s name as well.

   ![image](https://github.com/user-attachments/assets/4dd90272-d2c6-442a-966e-af4f0b6b5206)

6. Nagios Server Configuration

   First, Our base Nagios installation does not support performing remote checks with NRPE. We need to add that capability by installing the nagios-nrpe- 
   plugin package.

   `sudo apt update` and `sudo apt install -y nagios-nrpe-plugin`

    ![image](https://github.com/user-attachments/assets/dce0b87b-e053-464e-befb-c2b0d59111c9)

    Next, create a new hostgroup with a name like “remote-disks” in the config.pp file in the nagios module. Place your db-a host in this new hostgroup. 
    Also, add apps-a and backup-a after successfully testing on db-a.

    ![image](https://github.com/user-attachments/assets/2d437656-ccf5-4c43-b2fc-57aa243ad4a3)

    Next, create a new service that performs the disk check via NRPE. The command to do this is check_nrpe!check_dev_root. This command is defined in the 
    file /etc/nagios-plugins/config/check nrpe.cfg. The single argument, check_dev_root, is the name of the command we set up in the nrpe.cfg file on the 
    remote system.

    ![image](https://github.com/user-attachments/assets/480cd11b-f746-4a5d-9a0a-f8311f8d8dc8)

    Apply the changes in the management server and restart the nagios.service.
  
    ![image](https://github.com/user-attachments/assets/d0df5759-85ae-4aa7-bf3b-24985fd119f4)

    ![image](https://github.com/user-attachments/assets/dbb9611e-19a1-4332-8591-d00bcb373932)

7. Apply the module in the apps-a and backup-a server. 

   **Note:Edit the site.pp file in the management server to include the nrpe module for db-a, backup-a and apps-a**

   ![image](https://github.com/user-attachments/assets/3d21099a-731e-44c7-b1f1-bf922c47fbd2)

   ![image](https://github.com/user-attachments/assets/f60a7998-57bb-4c3c-b7c6-e70f503a8e4d)

8. Verification

   ![image](https://github.com/user-attachments/assets/da4e8cd8-e9d4-4590-a0bc-634c9f4476d8)

   ![image](https://github.com/user-attachments/assets/fefa23ac-f438-46c3-b617-1a2064d6d512)







    


 



