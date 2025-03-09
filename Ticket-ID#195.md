### Applying the NTP module to the nodes.
* To apply the module to your nodes, add the following line to each node definition in(Management Server) /etc/puppetlabs/code/environment/production/manifests/site.pp:

  `include ntp_service`

   ![image](https://github.com/user-attachments/assets/eee99c7c-01a5-4a31-a21d-a93d142a637f)

   Then, run the Puppet agent on each machine using the command:

   `sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-a --no-daemonize --verbose --onetime`

   **Below is the screenshot of the application of the module on the apps server. Do, this for all the servers.**
      
   ![image](https://github.com/user-attachments/assets/31730c04-61da-47ea-923c-3665eae66001)

* **Testing the NTP Configuration**

   To verify that your NTP configuration is working, follow these steps:

1. **Verify the NTP Service is Running**

   Check the status of the NTP service on both the server and clients:

   `sudo systemctl status ntp`
   
   ![image](https://github.com/user-attachments/assets/5c3e971e-3b29-439f-b0a0-39344b0fec79)

2. **Check NTP Synchronization**

   Use the **ntpq -p** command to check synchronization:

   `ntpq -p`
  
   ![image](https://github.com/user-attachments/assets/90871c4d-9429-42c7-a299-52c41e1465f3)

   Use the following command to check the synchronization status:

   `ntpstat`
   
   ![image](https://github.com/user-attachments/assets/9fd1dd1d-e4bc-44b7-80d4-47a6c0cb06ae)

3. **Verify Time Accuracy**

   Check the system time on both the server and clients:
   `date`

   Management Server(Master)
   
   ![image](https://github.com/user-attachments/assets/e3858b49-c2fb-48d8-8a2a-5307be4c5b5c)

   Apps Server(Node)
   
   ![image](https://github.com/user-attachments/assets/223531ca-7971-4de8-a8cb-2a34abc05d8d)

   **NOTE: Ensure the times are consistent (within milliseconds).**






