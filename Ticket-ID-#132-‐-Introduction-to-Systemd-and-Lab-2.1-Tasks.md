# Turn bash scripts into systemd service files  

1. Create a shell script in your home directory  
  
![{64AC7098-9AD7-4C33-BC53-C231EEE8C796}](https://github.com/user-attachments/assets/fe5ab6ee-899b-4d6d-b2fd-501255cbc3ab)
  
2. Make the file executable  
  
![{FD923EC7-49F2-4027-A98C-3BD974F78723}](https://github.com/user-attachments/assets/f014406d-ef63-4982-b99f-e7bf2fb74a2d)
  
3. When executing the file I found it was taking too long so I changed the sleep to 5  

  
![{59E23B5E-E231-47C5-AA19-DC8E943779D6}](https://github.com/user-attachments/assets/363ae635-b8ed-462d-b595-c19ad0b45805)
  
Here you can see it is running  
   
![{9C6B2BE8-C2CB-4F65-9DB3-600EBA54460F}](https://github.com/user-attachments/assets/53d78a5a-1450-48a6-8caa-01ef6581bc1b)  
  
4. Create a service file for the hello.sh script  
  
![{CEE951C5-2274-4540-85DA-6AEE96736122}](https://github.com/user-attachments/assets/513ad60d-8d70-4ff3-850a-9bacb20f4c7d)  
  
![{DD9C62CE-64B7-4C9F-BA91-7D85D341F5F8}](https://github.com/user-attachments/assets/2e2b0f8b-fd7d-4fca-ae89-d635656925e5)
  
5. Copy this le to /etc/systemd/system  
  
![{3C09A706-2605-4050-A5C3-F643734E414C}](https://github.com/user-attachments/assets/db7ca82e-75b0-47b6-a853-bc2ceea053f2)  
  
  
6. Start the new service with the command  
  
`systemctl start hello.service`  
  
![{31774EDF-7F5E-41AC-B568-6B88A399C150}](https://github.com/user-attachments/assets/44a9b890-3f21-449b-b39d-49f17928e045)  
  
  
7. Check that it is running with the command  

`systemctl status hello.service`  

![{85EB5D69-FBCE-405F-9690-3D1F83AE69E6}](https://github.com/user-attachments/assets/aee3d7e9-579c-462f-b769-c41680339353)  
  
8. Stop the service from running with the command  
  
`systemctl stop hello.service`  
  
  
![{50FC4D6A-4BA4-45A8-B29A-642D7BE6339A}](https://github.com/user-attachments/assets/2f19232e-52eb-4d93-958e-21701fe776ad)  
  
9. Verify that it has stopped with the command  
  
`systemctl status hello.service`  
  
![{B7E609A5-C650-4FFF-B290-5A0124AAD3CB}](https://github.com/user-attachments/assets/9677cba9-2c15-4a42-84f3-be840733f411)
  


  







