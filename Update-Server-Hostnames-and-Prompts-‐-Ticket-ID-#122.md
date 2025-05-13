### Update server hostnames and prompts
After establishing SSH connection to the server, used the following command to change the hostname.
* `sudo hostnamectl set-hostname examplename-group`
* Restart the server to apply changes. (`sudo systemctl reboot`)

For example, the management server was given the hostname **mgmt-a**. Similarly, **backup-a**, **db-a** and **apps-a** for Backup, Database and Application Server respectively.

Below is the screenshot of the server terminal confirming the hostname changes.

* ![image](https://github.com/user-attachments/assets/2d7549a0-24c9-43f0-aae9-3bf2e4244a3b)
* ![image](https://github.com/user-attachments/assets/cf67369b-5605-4c66-b6e4-69ef0064cd1e)
* ![image](https://github.com/user-attachments/assets/6c101273-7d87-4baf-8cac-b2585aa4c703)
* ![image](https://github.com/user-attachments/assets/e622a85b-75fe-4b45-8198-c61db3e2d583)

