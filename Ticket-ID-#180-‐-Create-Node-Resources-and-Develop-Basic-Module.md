### Creating a Puppet Module
* **Step 1- Create the following directories, all under /etc/puppetlabs/code/modules on the management server.**
  * 1. Use the following command to get to the specified location: 

       `cd /etc/puppetlabs/code/modules`

       ![image](https://github.com/user-attachments/assets/b28b374e-ce60-4ff5-acfe-8ba6d15209a8)

  * 2. Use the **mkdir** command to create the following directories:
       
       `sudo mkdir sudo`
       
       ![image](https://github.com/user-attachments/assets/47df9156-ba9d-4899-99f0-2032d49154c8)

       Within the sudo directory we will now create 3 subdirectories. Follow the commands below.

       Use the `cd sudo` command to change directory.
     
       ![image](https://github.com/user-attachments/assets/54d75989-ebf4-4c30-8b8d-f72b1aa61800)

       Use the following command to create the three subdirectories.

       `sudo mkdir {files,templates,manifests}`  
     
       ![image](https://github.com/user-attachments/assets/7ef9aca1-5cd8-4744-84d6-85e586d0c5b5)

  * 3. Now, we create the file sudo/manifests/init.pp. Every module must have this basic structure.

       `sudo touch manifests/init.pp`

       ![image](https://github.com/user-attachments/assets/f2b90b1b-5fb9-4aea-a159-0112c2d51c3e)

  * 4. Edit the init.pp file so that it contains the following:
       ```puppet
       class sudo {
         package { 'sudo':
         ensure => present,
         }

         file { '/etc/sudoers':
           owner   => 'root',
           group   => 'root',
           mode    => '0440',
           source  => 'puppet:///modules/sudo/etc/sudoers',
           require => Package['sudo'],
         }
       }


  * 5. Use the following command to edit the init.pp file and paste the above code.

       `sudo nano manifests/init.pp`
        
       ![image](https://github.com/user-attachments/assets/82d8b519-5c48-400e-8344-b85fe2b050da)

  * 6. Obtain a verified copy of your sudoers file and copy it to:

       `/etc/puppetlabs/code/modules/sudo/files/etc/sudoers`

       Use the command below to copy the sudoers file from /etc directory into the specified directory.

       `sudo cp /etc/sudoers /etc/puppetlabs/code/modules/sudo/files/etc/sudoers`

       **NOTE: First make the /etc directory in the files directory. Use command `sudo mkdir -p /etc/puppetlabs/code/modules/sudo/files/etc`**

       Verify that the file has been copied by running the command: `ls /etc/puppetlabs/code/modules/sudo/files/etc/`

       ![image](https://github.com/user-attachments/assets/5c0462a1-3680-4216-b31a-16fb4e02fc64)

### **Troubleshooting done while applying configuration to node (Database server)**
1. Syntax error in the site.pp file. The screenshot of the error while testing the configuration on node.

   ![image](https://github.com/user-attachments/assets/c317fdf7-ed5e-4b32-bc2d-03af0747db7a)

   **Troubleshooting steps-** The **include sudo** directive was written in the package block, removed it from there.

     ![image](https://github.com/user-attachments/assets/5154f587-06b7-4ecd-abe0-0b9b1133b806)

2. Permission denied to read the sudoers file in the module.

   ![image](https://github.com/user-attachments/assets/4c5b6b42-a106-467a-8786-44f3891b7fb5)

   **Troubleshooting steps-** Changed the ownership to the Puppet user and group using the following command and restarting the puppet server.

   `sudo chown -R puppet:puppet /etc/puppetlabs/code/modules/sudo/files/`

   `sudo systemctl restart puppetserver`

   ![image](https://github.com/user-attachments/assets/c310a86d-68aa-4df8-9581-fd5224981e9f)

**Screenshot of successful application of the module to the node**

![image](https://github.com/user-attachments/assets/e4f46ad7-9ee6-4ae4-8fe0-ebfa54ef67ff)




      


   







