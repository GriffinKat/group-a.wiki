### Applying the NTP module to the nodes.
* To apply the module to your nodes, add the following line to each node definition in(Management Server) /etc/puppetlabs/code/environment/production/manifests/site.pp:

  `include ntp_service`

   ![image](https://github.com/user-attachments/assets/eee99c7c-01a5-4a31-a21d-a93d142a637f)

   Then, run the Puppet agent on each machine using the command:

   `sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-a --no-daemonize --verbose --onetime`

   **Below is the screenshot of the application of the module on all the servers.**
      
   ![image](https://github.com/user-attachments/assets/31730c04-61da-47ea-923c-3665eae66001)
   
   ![image](https://github.com/user-attachments/assets/a4ff8dbe-5ea6-40ab-b590-e2267077993e)
   
   ![image](https://github.com/user-attachments/assets/585e3b0c-2c8c-43f4-abb6-59364ee876ad)

* **Testing the NTP Configuration**

   To verify that your NTP configuration is working, follow these steps:

1. **Verify the NTP Service is Running**

   Check the status of the NTP service on both the server and clients:

   `sudo systemctl status ntp`
   
   ![image](https://github.com/user-attachments/assets/5c3e971e-3b29-439f-b0a0-39344b0fec79)

   ![image](https://github.com/user-attachments/assets/6b3c159b-b9dc-4828-ae84-84ea2d00fd9d)

   ![image](https://github.com/user-attachments/assets/ba8d5224-ad38-48e5-88a6-815c53db208e)

2. **Check NTP Synchronization**

   Use the **ntpq -p** command to check synchronization:

   `ntpq -p`
  
   ![image](https://github.com/user-attachments/assets/90871c4d-9429-42c7-a299-52c41e1465f3)
   
   ![image](https://github.com/user-attachments/assets/4b40e00d-fdaa-4958-a18d-1075fc77e68b)

   ![image](https://github.com/user-attachments/assets/071aa874-64d7-4e46-a5d7-3b274f435a86)

   Use the following command to check the synchronization status:

   `ntpstat`
   
   ![image](https://github.com/user-attachments/assets/9fd1dd1d-e4bc-44b7-80d4-47a6c0cb06ae)
   
   ![image](https://github.com/user-attachments/assets/7552108a-9d3f-4459-a6a3-7d4f327bb96f)
   
   ![image](https://github.com/user-attachments/assets/c5d0c0ea-fba4-4037-9c16-0f8dd728db7e)

3. **Verify Time Accuracy**

   Check the system time on both the server and clients:
   `date`

   Management Server(Master)
   
   ![image](https://github.com/user-attachments/assets/e953ef23-5138-4028-a7c3-a523e790dbe5)

   Apps Server(Node)
   
   ![image](https://github.com/user-attachments/assets/b4b0f000-7e38-41ac-bfcb-4368ff1c4e43)

   Backup Server(Node)
   
   ![image](https://github.com/user-attachments/assets/e48bfc7c-d156-40a1-af3b-0c3d4c9e9d31)

   Database Server(Node)
   
   ![image](https://github.com/user-attachments/assets/0687d885-20d8-4117-9b20-fd018b870ed8)

   **NOTE: Ensure the times are consistent (within milliseconds).**






