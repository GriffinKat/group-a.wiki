### Install and configure Puppet Master on Management Server
* **Step 1- Use the following command to update the server to ensure proper network connectivity.**
  
  `sudo apt update && sudo apt upgrade`

  ![image](https://github.com/user-attachments/assets/c492750e-0a2f-492d-a1f4-abe6b0b4ba1e)

  ![image](https://github.com/user-attachments/assets/3330d9e5-1ea3-40ab-81ea-161b6ec70f03)

  Follow the prompts on the screen to upgrade. Click **OK** on the screen below.
  
  ![image](https://github.com/user-attachments/assets/a1b46a07-3919-4e1d-9e98-fedf1c7f5911)

* **Step 2- Add host entries to /etc/hosts file on all the servers to map private IP's to the hostname.**

  Use the following command to get the private IP of the management server.
  
  `ip addr show`
   
  ![image](https://github.com/user-attachments/assets/80a3802c-6d70-435f-81fb-3b05ee8acbc3)

  **NOTE: Follow the same command to get the private IP of all the servers.**

  Now, edit the /etc/hosts file on the server and add the following lines under the first entry(for localhost): 

  ![image](https://github.com/user-attachments/assets/99a190dc-99da-4e0f-bc43-fe1cc13ee3d5)

* **Step 3- Test connectivity by pinging Database server form the management server by pinging using hostname.**

  ![image](https://github.com/user-attachments/assets/c4a7fef6-6a73-45ce-a5ab-7294fcaa880e)

* **Step 4- Setup the PuppetMaster.**

  * **1. Add the puppet repository:**

       `wget https://apt.puppetlabs.com/puppet7-release-jammy.deb`

       ![image](https://github.com/user-attachments/assets/dd086043-de60-4df3-aa29-e26998710133)

       `sudo dpkg -i puppet7-release-jammy.deb`

       ![image](https://github.com/user-attachments/assets/19b30fed-81f1-4fe1-aefb-92e948916666)

       `sudo apt update`

       ![image](https://github.com/user-attachments/assets/951a464a-0a6e-4de1-bb54-a009d3969d61)

  * **2. Install the Puppet server package:**

       `sudo apt install puppetserver -y`

       **NOTE: The puppet server was already installed on the server, but just follow the instructions on the prompt for restarting services and puppet 
               master will be installed.**

       ![image](https://github.com/user-attachments/assets/24647827-9417-477c-a076-4d51b5191369)

  * **3. Configure the Puppet server:**

       Edit the Puppet server configuration file /etc/puppetlabs/puppet/puppet.conf

       Add the following lines under the [main] section marker:
       
        `[main]`

        `certname = mgmt-a.oe2.org.nz`

        `server = mgmt-a`

        `runinterval = 1h`

        `strict_variables = true`
       
        ![image](https://github.com/user-attachments/assets/79230619-c8d7-4d8a-9700-34936d536d58)

  * **4. Navigate to the directory **/etc/puppetlabs/code/environments/production/manifests/**. In this directory, create the file **site.pp**. It should 
         be empty for now.**

       `cd /etc/puppetlabs/code/environments/production/manifests/`

       ![image](https://github.com/user-attachments/assets/5bb8e53f-f1f3-48a7-8349-9e8ba661d6c8)

       Create the file **site.pp** using the following command
    
       `sudo touch site.pp`

       ![image](https://github.com/user-attachments/assets/6bcb305f-c1d9-4bc0-925c-600a32158d5c)

  * **5. Restart puppetmaster with the following command:**

       `sudo systemctl restart puppetserver`

  * **6. Start and enable the Puppet server:**
 
       `sudo systemctl start puppetserver`

       `sudo systemctl enable puppetserver`
        
       ![image](https://github.com/user-attachments/assets/67e681a3-bce9-4d52-84dc-87705b385b30)

  * **7. Verify the Puppet server is running:**

       `sudo systemctl status puppetserver`   
     
       ![image](https://github.com/user-attachments/assets/c45ddd62-983d-4d97-9c0f-2a1494f2ec00)

  * **8. Execute the puppet agent test command**

       `sudo  /opt/puppetlabs/bin/puppet agent --test`

       **NOTE: We will have to make an entry into the site.pp file for this command to work. The details of which are mentioned 
               later in the document.**

       ![image](https://github.com/user-attachments/assets/e74769b4-68ff-46e9-aa56-9d01aa86a9ef)


* **Step 5- Certificate Management**

  * **1. View pending certificate requests on the master using:**

       `sudo puppetserver ca list --all`

       ![image](https://github.com/user-attachments/assets/90bc4729-0040-482a-9337-7423a1ae78a5)

  * **2. Sign a specific agent’s certificate:** 

       `sudo puppetserver ca sign --certname backup-a.oe2.org.nz`

       `sudo puppetserver ca sign --certname apps-a.oe2.org.nz`
       
       ![image](https://github.com/user-attachments/assets/cb1e68e8-b10b-496c-841c-1691664e0062)

       **NOTE: Here I signed the requested certificates for two servers, backup and application respectively.**

* **Step 6- Sample agent configuration**

  **NOTE: The following documentation is for the application server. We have to follow the same for the other agent servers.**

  Now we will try to achieve configurations pulled from the master to the agent. To begin, make sure that vim is not installed on the application server 
  by running the following command.

  `sudo apt remove vim.`

  ![image](https://github.com/user-attachments/assets/fb85a316-9233-4fff-a8c6-122b7b7e101a)

   Next, edit the site.pp created earlier on the management server and put the following text in it:

   node 'apps-a.oe2.org.nz' {

     package { 'vim': ensure => present }

   }

  ![image](https://github.com/user-attachments/assets/160c2ee0-eea2-4ed0-9af1-210619ab89dd)

  **NOTE: The above screenshot shows the entry for application server only. Do the same for all the servers in the site.pp file.**

  Now, re-run the agent on the application server using the following command.

  `sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-a --no-daemonize --verbose --onetime`

  ![image](https://github.com/user-attachments/assets/d2a1f5a2-a9a7-420c-a491-00c302528056)

  The above screenshot confirms the configuration from Master was applied to the application server and the screenshot below confirms that vim was 
  installed.
  
  ![image](https://github.com/user-attachments/assets/2b2b9a93-2faa-4dcb-b4ac-3547d92892f5)












   
      








 

