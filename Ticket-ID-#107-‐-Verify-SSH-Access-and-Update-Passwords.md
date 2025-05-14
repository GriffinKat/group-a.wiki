### Verify SSH access and update password
* Step 1- Open putty and enter the server's IP address and establish an SSH connection. Below is the screenshot of the putty configuration and SSH connection to the Application Server.

![image](https://github.com/user-attachments/assets/f5532d22-fc6d-4a42-8cfd-7fdd87a9c817)
![image](https://github.com/user-attachments/assets/d2269ef0-7db9-42fb-be24-0cbdc64635d6)

* Step 2- To change the default password use the command `passwd` on the linux terminal for the server and follow the prompt.

![image](https://github.com/user-attachments/assets/9d17c7d9-3150-44a0-bc42-3bf8b0b851e8)

**Password changed successfully** message will be displayed.

The above steps were followed for the rest of the servers and made changes successfully.

### Secure password storage and sharing
For this purpose, we used the **KeePass** software to store the password for our servers and share the .kdbx file to share securely.
* Step 1- Created a new database in the KeePass GUI and added an entry to store our server passwords.

![image](https://github.com/user-attachments/assets/00f1c98e-d31a-4a5f-a9fb-d292e8da842c)

* Step 2- Created a master password and shared it verbally during the meeting to enhance security and prevent breaches.
* Step 3- Securely transferred the .kdbx file to a team member for access.