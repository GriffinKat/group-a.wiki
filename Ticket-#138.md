### Install and configure Puppet Master on Management Server
* Step 1- Use the following command to update the server to ensure proper network connectivity.
  
  `sudo apt update && sudo apt upgrade`

  ![image](https://github.com/user-attachments/assets/c492750e-0a2f-492d-a1f4-abe6b0b4ba1e)

  ![image](https://github.com/user-attachments/assets/3330d9e5-1ea3-40ab-81ea-161b6ec70f03)

  Follow the prompts on the screen to upgrade. Click **OK** on the screen below.
  
  ![image](https://github.com/user-attachments/assets/a1b46a07-3919-4e1d-9e98-fedf1c7f5911)

* Step 2- Add host entries to /etc/hosts file on all the servers to map private IP's to the hostname.

  Use the following command to get the private IP of the management server.
  
  `ip addr show`
   
  ![image](https://github.com/user-attachments/assets/80a3802c-6d70-435f-81fb-3b05ee8acbc3)

  **NOTE: Follow the same command to get the private IP of all the servers.**

  Now, edit the /etc/hosts file on the server and add the following lines under the first entry(for localhost): 

  ![image](https://github.com/user-attachments/assets/99a190dc-99da-4e0f-bc43-fe1cc13ee3d5)

* Step 3- Test connectivity by pinging Database server form the management server by pinging using hostname.

  ![image](https://github.com/user-attachments/assets/c4a7fef6-6a73-45ce-a5ab-7294fcaa880e)

* Step 4- Setup the PuppetMaster

  * 1. Add the puppet repository:

       `wget https://apt.puppetlabs.com/puppet7-release-jammy.deb`

       ![image](https://github.com/user-attachments/assets/dd086043-de60-4df3-aa29-e26998710133)

       `sudo dpkg -i puppet7-release-jammy.deb`

       ![image](https://github.com/user-attachments/assets/19b30fed-81f1-4fe1-aefb-92e948916666)

       `sudo apt update`

       ![image](https://github.com/user-attachments/assets/951a464a-0a6e-4de1-bb54-a009d3969d61)

  * 2. Install the Puppet server package:

       `sudo apt install puppetserver -y`

       **NOTE: The puppet server was already installed on the server, but just follow the instructions on the prompt for restarting services and puppet 
               master will be installed.**

       ![image](https://github.com/user-attachments/assets/24647827-9417-477c-a076-4d51b5191369)

  * 3. Configure the Puppet server:

       Edit the Puppet server configuration file /etc/puppetlabs/puppet/puppet.conf

       Add the following lines under the [main] section marker:
       
        `[main]`

        `certname = mgmt-a.oe2.org.nz`

        `server = mgmt-a`

        `runinterval = 1h`

        `strict_variables = true`
       
        ![image](https://github.com/user-attachments/assets/79230619-c8d7-4d8a-9700-34936d536d58)

  * 4. Navigate to the directory **/etc/puppetlabs/code/environments/production/manifests/**. In this directory create the file **site.pp**. It should be 
       empty for now.

       `cd /etc/puppetlabs/code/environments/production/manifests/`

       ![image](https://github.com/user-attachments/assets/5bb8e53f-f1f3-48a7-8349-9e8ba661d6c8)

       Create the file **site.pp** using the following command
    
       `sudo touch site.pp`

       ![image](https://github.com/user-attachments/assets/6bcb305f-c1d9-4bc0-925c-600a32158d5c)

  * 5. Restart puppetmaster with the following command:

       `sudo systemctl restart puppetserver`

  * 6. Start and enable the Puppet server:
 
       `sudo systemctl start puppetserver`

       `sudo systemctl enable puppetserver`
        
       ![image](https://github.com/user-attachments/assets/67e681a3-bce9-4d52-84dc-87705b385b30)

  * 7. Verify the Puppet server is running:

       `sudo systemctl status puppetserver`   
     
       ![image](https://github.com/user-attachments/assets/c45ddd62-983d-4d97-9c0f-2a1494f2ec00)

  * 8. Execute the puppet agent test command

       `sudo  /opt/puppetlabs/bin/puppet agent --test`

       **NOTE: We will have to make an entry into the site.pp file for this command to work. The details of which are mentioned 
               later in the document.**

       ![image](https://github.com/user-attachments/assets/e74769b4-68ff-46e9-aa56-9d01aa86a9ef)





   
      








 

