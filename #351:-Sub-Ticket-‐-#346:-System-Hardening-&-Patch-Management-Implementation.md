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
  
![{D01AECBE-1218-4644-8A70-60301634BAEA}](https://github.com/user-attachments/assets/62795f9d-b5fb-41f5-a15a-8ebf7d0e1274)  
  
Step 3: Test the configuration on the puppet nodes  
  
In each of the servers run the command  
  
`sudo puppet agent --test`  OR  
  
`sudo /opt/puppetlabs/bin/puppet agent --test`  

  
![{1F560365-B6B7-46D0-8C40-23312004393A}](https://github.com/user-attachments/assets/55965d8e-c842-45c2-b090-568d14d596db)

![{DAD1B596-BAA7-4B59-98E8-24F6FD74C64B}](https://github.com/user-attachments/assets/ba4a502f-fbde-40d1-86c9-074452b461dd)  
  
![{0C740A5A-06AD-474A-94C1-C5BE2322FAB1}](https://github.com/user-attachments/assets/dc61452b-3675-4eab-b663-013b9aae9732)  
  



