## Step 1: Configure MySQL remote login.
**On the Database Server (db-a)**
1. Log in to MySQL and create the ownCloud database:

   `sudo mysql -u root -p`

    ![{2830376A-47A0-41A2-B858-03E1B745B7A9}](https://github.com/user-attachments/assets/541cc208-08fc-49a4-8db8-d17539a62a11)

   **NOTE: After entering the sudo password, just press enter to login to the MariaDB database.**

2. We will create a dedicated database for ownCloud to use. Then, we will create a separate MySQL user account to manage the newly created database. 
   Creating one-function databases and accounts is a good idea from a management and security standpoint. 

   `CREATE DATABASE owncloud;`

   `CREATE USER 'owncloud'@'apps-a' IDENTIFIED BY 'secure_password_123';`

   `GRANT ALL PRIVILEGES ON owncloud.* TO 'owncloud'@'apps-a';`

   `FLUSH PRIVILEGES;`

   `EXIT;`

   ![{39A09E9E-56E7-4F57-93F1-4C4F73094D9B}](https://github.com/user-attachments/assets/1948cfc1-ddf8-4577-9c4d-02c9484f8f94)

**On the Application Server**

1. Install MySQL client (required for ownCloud setup):

   `sudo apt install mysql-client-core-8.0`

   ![{99FD6085-E9D2-4F72-8EB6-AF75F1DA4C62}](https://github.com/user-attachments/assets/d1b53488-4064-4666-8ef8-6d0e53565018)


   `sudo apt install mysql-client`

   ![{4E2E368D-C70A-40F4-9019-5B6E6C090A09}](https://github.com/user-attachments/assets/13e19d5c-1782-44dc-9a1c-df3e92fabb50)

2. Test remote database connection:

   `sudo mysql -u owncloud -h db-a -p`

   • Enter password: secure_password_123

   • Verify connection: STATUS;

   • Exit: EXIT;

   ![{22303360-5115-46ED-B7F5-9E04BE9FF886}](https://github.com/user-attachments/assets/624a93db-de9b-4ba5-9bec-54e591948534)

## Step 2: PHP 8.1 Installation

We will also install a few additional PHP libraries that ownCloud uses to add extra functionality.

1. Add PHP repository and update packages:

   `sudo add-apt-repository ppa:ondrej/php`

   `sudo apt-get update`

   ![{61F78E65-05DD-4E33-BBA2-FCF37150327C}](https://github.com/user-attachments/assets/aaa4a24a-ca3b-4c20-a699-9e0d7edde061)

2. Install PHP 7.4 and required extensions:

   ```
      sudo apt install php7.4 libapache2-mod-php7.4 php7.4-common \
      php7.4-mbstring php7.4-xmlrpc php7.4-soap php7.4-apcu \
      php7.4-smbclient php7.4-ldap php7.4-redis php7.4-gd \
      php7.4-xml php7.4-intl php7.4-json php7.4-imagick \
      php7.4-zip php7.4-mysql php7.4-curl php7.4-bz2 php7.4-gmp
   ```

   ![{C92216AE-33EF-45AA-AF3A-5760D1445649}](https://github.com/user-attachments/assets/b33dbd93-29ce-4357-b1ed-14df85d1f171)

3. Configure PHP memory limit:

   `sudo sed -i 's/memory_limit = .*/memory_limit = 512M/' /etc/php/7.4/apache2/php.ini`

4. Verify PHP version:

   `php -v`

   ![{B9D40E48-D173-4871-A92C-D12529086348}](https://github.com/user-attachments/assets/06b04ec4-8cf5-4794-b8dd-333f68715777)

5. If PHP 7.4 isn’t default, configure it:

   `sudo update-alternatives --config php`

   • Select the option for PHP 7.4

   • Verify again: php -v

## Step 3: Apache Web Server Configuration

1. Install Apache:

   `sudo apt install apache2`

   ![{3ED5E1AC-4727-4CAC-AA09-792BB43CFD13}](https://github.com/user-attachments/assets/69aed95d-5630-4d8f-82de-263574d0ef49)

2. Configure firewall:

   `sudo ufw enable`

   `sudo ufw allow "Apache Full"`

   `sudo ufw status`

   ![{A3A49BF2-BCC8-420F-AA0B-37AD4918D43B}](https://github.com/user-attachments/assets/7390e94c-f8b6-40a0-9a1d-c0915eea220a)

3. Enable required modules:

   `sudo a2enmod dir env headers rewrite`

    `sudo systemctl restart apache2`

4. Verify Apache is running:

   `sudo systemctl status apache2`

   ![{22CD80D6-40E8-4D50-AA27-F16C1B0864E9}](https://github.com/user-attachments/assets/ad8a5bc4-86db-4508-8c14-0a2469bcb8a3)

## Step 4: ownCloud Installation

1. Add ownCloud repository for Ubuntu 22.04:

   ```
      echo 'deb http://download.opensuse.org/repositories/isv:/ownCloud:/server:/10/Ubuntu_22.04/ /' | \
      sudo tee /etc/apt/sources.list.d/owncloud-server-10.list
   ```

   ![{B324126C-B60F-41BA-8501-92FB3F259B8D}](https://github.com/user-attachments/assets/7b7aa7ad-ee41-4793-bc63-89118e1693ae)

2. Add repository key:

   ```
      curl -fsSL https://download.opensuse.org/repositories/isv:ownCloud:server:10/Ubuntu_22.04/Release.key | \
      gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/isv_ownCloud_server_10.gpg >/dev/null
   ```

   ![{4807E11D-B695-41CF-86DB-507032597B3C}](https://github.com/user-attachments/assets/f12c5547-d067-4352-ba56-da88c123825d)

3. Update and install ownCloud:

   `sudo apt update`

   ![{3F5CA7F5-69A8-4529-BD02-50E3FBA6F88C}](https://github.com/user-attachments/assets/51b5a4c3-bb74-4c58-a076-543b21dcf47b)

   `sudo apt install owncloud-complete-files`

   ![{F0F6C476-B4FD-40B7-BF7A-917D3955FBBE}](https://github.com/user-attachments/assets/a3c9ebcb-1423-4ad9-a507-a73d8fb9ba6e)

## Step 5: Apache Configuration for ownCloud

1. Create configuration file:

   `sudo nano /etc/apache2/sites-available/owncloud.conf`

2. Add this secure configuration

   ```
      <VirtualHost *:80>
          ServerName group-a.op-bit.nz
          DocumentRoot /var/www/owncloud

          <Directory /var/www/owncloud>
              Options -Indexes +FollowSymLinks
              AllowOverride All
              Require all granted
              DirectoryIndex index.php
              FallbackResource /index.php

              <IfModule mod_dav.c>
                  Dav off
              </IfModule>

              SetEnv HOME /var/www/owncloud
              SetEnv HTTP_HOME /var/www/owncloud
          </Directory>

          ErrorLog ${APACHE_LOG_DIR}/error.log
          CustomLog ${APACHE_LOG_DIR}/access.log combined
      </VirtualHost>
   ```

   ![{900F4A3B-2444-411E-805F-04AB56C5C351}](https://github.com/user-attachments/assets/e9e4287f-5995-4a1a-984a-1513f443a3c7)

3. Install required Apache modules:

   `sudo a2enmod ssl headers env rewrite dir mime setenvif`

   ![{7A90EB2E-CF63-4C05-9F20-7BDD984EDF7B}](https://github.com/user-attachments/assets/bd5559e2-0dd5-43cc-ba75-0711b9b0c665)

4. Enable site and restart Apache:

   ###  Disable default site

   `sudo a2dissite 000-default.conf`

   ###  Enable owncloud config

   `sudo a2ensite owncloud.conf`
   
   ###  Restart Apache
   
   `sudo systemctl restart apache2`

   ![{9AEB1F37-2D85-4AFA-A8D6-E9F3DDD5BB8E}](https://github.com/user-attachments/assets/46f64ad2-b882-4440-8ca8-cfff48f5f8e0)

5. Set proper permissions:

   `sudo chown -R www-data:www-data /var/www/owncloud/`

   `sudo find /var/www/owncloud/ -type d -exec chmod 755 {} \;`

   `sudo find /var/www/owncloud/ -type f -exec chmod 640 {} \;`

## Step 6: Final ownCloud Setup

1. Access ownCloud in browser:

   • URL: http://group-a.op-bit.nz/owncloud

2. Complete the setup wizard:

   • Create admin account (e.g., admin/UseStrongPasswordHere123!)

   • Database configuration:

      – MySQL/MariaDB

      – Username: owncloud

      – Password: secure_password_123

      – Database: owncloud

      – Host: db-x

   • Click "Finish setup"

   ![{A1B8D912-161F-46C5-898B-0A9A45FB1AE1}](https://github.com/user-attachments/assets/1c8ff08e-d46c-47df-ace4-ce89c8e28ed5)

   ![{2CACEFC4-B7AA-4622-B226-0571DE0CECF4}](https://github.com/user-attachments/assets/7fbf555e-1f0c-4ec2-bc32-8ac04947ae40)

3. Configure trusted domains:
   
   `sudo -u www-data php /var/www/owncloud/occ config:system:set trusted_domains 1 --value=group-a.op-bit.nz`

   ![{6368EF6F-0E0F-4925-A6F3-C4FA0FB37228}](https://github.com/user-attachments/assets/71607087-a0a9-4acd-af9c-ded8ee3b1eb2)







