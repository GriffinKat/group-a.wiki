# Harden SSH & Configure the fail2ban service to stop brute force password attacks
  
### Step 1: Create a puppet module  
  
![{7F626A8A-A008-40F4-882D-BEE24CC59490}](https://github.com/user-attachments/assets/33a0dddd-e344-4035-8021-a3133405d164)  
  
### Step 2: Create files to install fail2ban and harden ssh using jail.local
  
  
In the manifests directory create 'init.pp'  
  

class fail2ban {  
  package { 'fail2ban':  
    ensure => installed,  
  }  
  
  file { '/etc/fail2ban/jail.local':  
    ensure  => file,  
    source  => 'puppet:///modules/fail2ban/jail.local',  
    owner   => 'root',  
    group   => 'root',  
    mode    => '0644',  
    notify  => Service['fail2ban'],  
  }  
  
  service { 'fail2ban':  
    ensure => running,  
    enable => true,  
  }  
}  
  
  
![{481D4B19-5EF4-4402-8FAB-FEF2BE658A3B}](https://github.com/user-attachments/assets/4ed7abb1-0b62-4017-b2fe-70653afbb09c)  

  
In the files folder create 'jail.local'  
  

[sshd]  
enabled = true  
port    = ssh  
filter  = sshd  
logpath = /var/log/auth.log  
maxretry = 4  
bantime  = 1800  
findtime = 900  
  
![{77AD225E-27A1-4794-A7D1-1A443B4D9EB6}](https://github.com/user-attachments/assets/7b5fabe3-7963-48b7-b068-72566591a4fd)
  
In the /etc/puppetlabs/code/environments/production/manifests/site.pp file apply the module to the nodes by adding 'fail2ban' to each node  
  
![{E2D33F66-437E-4D9E-A30E-BF409CC432DE}](https://github.com/user-attachments/assets/d11e8142-e467-4798-b4c5-3908ffe2e21f)  
  
  
Step 3: Test the configuration on the puppet nodes  
  
In each of the servers run the command  
  
`sudo puppet agent --test`  OR  
  
`sudo /opt/puppetlabs/bin/puppet agent --test`  

  
![{1F560365-B6B7-46D0-8C40-23312004393A}](https://github.com/user-attachments/assets/55965d8e-c842-45c2-b090-568d14d596db)

![{DAD1B596-BAA7-4B59-98E8-24F6FD74C64B}](https://github.com/user-attachments/assets/ba4a502f-fbde-40d1-86c9-074452b461dd)  
  
![{0C740A5A-06AD-474A-94C1-C5BE2322FAB1}](https://github.com/user-attachments/assets/dc61452b-3675-4eab-b663-013b9aae9732)  
  
![{08965E19-140C-4DF6-9306-E24BD75DBDFA}](https://github.com/user-attachments/assets/8e0b7be9-9a1a-4f41-b67b-44cd0086293c)  
  
  
Step 4: Check if fail2ban is running using this command  
  
`sudo systemctl status fail2ban`  
  
![{51BB937C-8803-4183-B4D9-D1A5F3DBB41D}](https://github.com/user-attachments/assets/c8263209-67cd-4874-bef4-98957ef8a48b)  
  
![{04E0936B-C3C6-4C4C-8163-CFD8C66C06BD}](https://github.com/user-attachments/assets/2f49e1b7-94b0-4b51-aa9e-7b06400def1c)
  
![{B8F473AF-AE6B-44EA-8807-264FC97201F4}](https://github.com/user-attachments/assets/8867504c-ed6f-4f8e-a9f3-301845da2085)  
  
![{F2853357-D0AB-46F1-8B77-9AA3F62CCD73}](https://github.com/user-attachments/assets/03cb3de1-5fe5-46fd-80b2-2a4eb6015452)  
  

# Update all system packages across all assigned servers using Puppet  
  
## Create a puppet module on the management server  
  
`sudo mkdir -p /etc/puppetlabs/code/environments/production/modules/system_update/manifests`   
  
In the manifests directory create an init.pp file  
`  `
`sudo nano /etc/puppetlabs/code/environments/production/modules/system_update/manifests/init.pp`  
  
![{1CA2A3BB-7016-443B-BDD6-CF188641F1B9}](https://github.com/user-attachments/assets/4aaa42a1-6db4-4e7a-96f6-c4c7c3f74c67)  
  
This code will create the system_update class that will fetch updates automatically, daily with the content => "APT::Periodic" command 
  
Add 'system_update' to the end of each node in the /etc/puppetlabs/code/environment/production/manifests/site.pp  
  
![{46161FB3-F02B-4F11-BF22-6C4014EC4A47}](https://github.com/user-attachments/assets/1ba59664-7e07-4aac-a06e-29774115a06c)  
  
Check that the module works using this command  
  
`sudo puppet agent --test`  
  
![{66D15180-FBA8-4580-92BF-D85A9F91FAFC}](https://github.com/user-attachments/assets/1d0f2594-2b27-4e8e-b654-c508671c8e84)  
  
![{95BC1485-3117-4915-BE1C-1B6DF8BA7788}](https://github.com/user-attachments/assets/e541881a-e8e1-4bb3-a517-617fdf3e8c8b)
  
![{66C710A9-63B5-4767-98EB-9AE131125D08}](https://github.com/user-attachments/assets/44b41ffd-6bff-493a-98ad-ae290da25f51)  
  
Verify that the servers are all up to date with the command  
  
`apt list --upgradable`  

![{3F088473-130D-4FE8-B467-AEF2DD00EE24}](https://github.com/user-attachments/assets/386c5fa2-7069-4e2c-828c-fc364e7f97df)  
  
This has not upgraded my server is not automatically updating  
  




