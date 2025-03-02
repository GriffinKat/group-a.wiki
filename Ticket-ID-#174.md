### Setup Puppet Agent on Applications Server
* Step 1- Use the following command to update the server to ensure proper network connectivity.

  `sudo apt update && sudo apt upgrade`

  ![image](https://github.com/user-attachments/assets/13ad1f4a-7cff-4cd8-9ab0-e848d101fa43)

  ![image](https://github.com/user-attachments/assets/8d19af6b-188b-4650-ba2b-82abb72c19ec)

  Press **OK** on the pink screens shown below.
  
  ![image](https://github.com/user-attachments/assets/db5271ca-a1f6-4cf6-81fb-9c003e6f61de)

  ![image](https://github.com/user-attachments/assets/ecf74c64-4a06-42a5-b1eb-ced421057cd6)

* Step 2- Add host entries to /etc/hosts file on all the servers to map private IP's to the hostname.

  Use the following command to get the private IP of the management server.
  
  `ip addr show`
   
  ![image](https://github.com/user-attachments/assets/d78de6ba-63a8-4783-af5b-6f937de83aaf)

  **NOTE: Follow the same command to get the private IP of all the servers.**

  Now, edit the /etc/hosts file on the server and add the following lines under the first entry(for localhost): 

  ![image](https://github.com/user-attachments/assets/99a190dc-99da-4e0f-bc43-fe1cc13ee3d5)

* Step 3- Test connectivity by pinging the management server form the application server by pinging using hostname.

  ![image](https://github.com/user-attachments/assets/e938b652-37a8-4214-b589-0a5ff00d1200)

* Step 4- Setup the Puppet Agent

  * 1. Add the puppet repository:
       
      `wget https://apt.puppet.com/puppet7-release-jammy.deb`

       ![image](https://github.com/user-attachments/assets/62ba996e-0acd-4f2f-9013-3f8e40a44fb7)
 
      `sudo dpkg -i puppet7-release-jammy.deb`
     
       ![image](https://github.com/user-attachments/assets/2f0d57c3-72f8-4b62-a31e-4526abebef1a)

      `sudo apt update`
     
       ![image](https://github.com/user-attachments/assets/f5b3419f-bd17-4d7d-bee0-b8275f102090)

  * 2. Install the Puppet agent package:

      `sudo apt install puppet-agent -y`
 
      ![image](https://github.com/user-attachments/assets/cfe3bea2-6bbc-4d46-83de-48a9620e5b28)





       




          
          

   