### Apply Puppet Module for MariaDB on DB Server
* To apply the module to a node, include the mariadb class in the node definition for your database server.

``` 
  node ’db-x.oe2.org.nz’ {
  include mariadb
  }
``` 
  Edit the site.pp file in **/etc/puppetlabs/code/environments/production/manifests$**

  ![image](https://github.com/user-attachments/assets/6efe5ef7-9884-4962-ab9d-18362e3a8080)

* Run the following command on the database server to apply the configuration from the Puppet Master.

  `sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-a --no-daemonize --verbose --onetime`
  
  ![image](https://github.com/user-attachments/assets/e0717f58-cb96-4b1d-b35c-a26a85146bd7)

### Verification

1. Check the status of the service by running the command.

   `sudo systemctl status mysql`

   ![image](https://github.com/user-attachments/assets/e94a06e3-44b7-45e7-9bd0-d029d90e2510)

2. Log into the Mariadb server with the default root user and review the logs. Use the following command to login. Enter the group password when prompted 
   for password.

   `sudo mysql -u root -p`

   ![image](https://github.com/user-attachments/assets/5da5d7c1-26da-4739-9cfa-aa8b79223e89)

   **Review the logs to check for errors during configuration and installation**

   `sudo cat /var/log/mysql/error.log`

   ![image](https://github.com/user-attachments/assets/4fd2f784-4b3b-4338-a094-594e358eff28)



