# Harden SSH & Configure the fail2ban service to stop brute force password attacks  
We were the unfortunate victims of an attack to our precious servers, because of this we need to update our security settings  
  
Hardening SSH means strengthening its security settings to reduce vulnerabilities  
  
fail2ban is a tool that scans log files and bans IPs showing malicious behavior — like too many failed SSH login attempts  
  
We will use Puppet to do this because it saves time, reduces errors and to ensure consistency  
   
  
## Step 1: Create a puppet module  
  
```sudo mkdir /etc/puppetlabs/code/modules/fail2ban  
    
cd sudo mkdir /etc/puppetlabs/code/modules/fail2ban  
  
sudo mkdir files  
  
sudo mkdir manifests  
  
cd files  
  
sudo touch jail.local  
  
cd ..
  
cd manifests  
  
sudo touch init.pp  
  
```


  
![{7F626A8A-A008-40F4-882D-BEE24CC59490}](https://github.com/user-attachments/assets/33a0dddd-e344-4035-8021-a3133405d164)  
  
<br>
<br> 
  
## Step 2: Create files to install fail2ban and harden ssh using jail.local
  
  
In the manifests directory add to 'init.pp'  
  

```puppet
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
``` 
  
  
![{481D4B19-5EF4-4402-8FAB-FEF2BE658A3B}](https://github.com/user-attachments/assets/4ed7abb1-0b62-4017-b2fe-70653afbb09c)  

  
In the files folder add to 'jail.local'  
  

```ini
[sshd]
enabled   = true
port      = ssh
filter    = sshd
logpath   = /var/log/auth.log
maxretry  = 4
bantime   = 1800
findtime  = 900
```
  
<br>
<br>
  
![{77AD225E-27A1-4794-A7D1-1A443B4D9EB6}](https://github.com/user-attachments/assets/7b5fabe3-7963-48b7-b068-72566591a4fd)
<br>
<br>  

  
## Apply the module to the nodes by adding 'fail2ban' to each node in 'Site.pp'  
  
```/etc/puppetlabs/code/environments/production/manifests/site.pp ```  
  
<br>
  
![{E2D33F66-437E-4D9E-A30E-BF409CC432DE}](https://github.com/user-attachments/assets/d11e8142-e467-4798-b4c5-3908ffe2e21f)  
  
  
<br> 
<br> 
  
## Step 3: Test the configuration on the puppet nodes  
  
In each of the servers run the command  
  
```sudo puppet agent --test```  OR  
  
```sudo /opt/puppetlabs/bin/puppet agent --test```   

### Database:  
  
![{1F560365-B6B7-46D0-8C40-23312004393A}](https://github.com/user-attachments/assets/55965d8e-c842-45c2-b090-568d14d596db)
  
### Backup:  
  
![{DAD1B596-BAA7-4B59-98E8-24F6FD74C64B}](https://github.com/user-attachments/assets/ba4a502f-fbde-40d1-86c9-074452b461dd)  
  
### Apps:  
  
![{0C740A5A-06AD-474A-94C1-C5BE2322FAB1}](https://github.com/user-attachments/assets/dc61452b-3675-4eab-b663-013b9aae9732)  
  
### Management:  
  
![{08965E19-140C-4DF6-9306-E24BD75DBDFA}](https://github.com/user-attachments/assets/8e0b7be9-9a1a-4f41-b67b-44cd0086293c)  
  
  
<br>
<br> 
  
## Step 4: Check if fail2ban is running using this command  
  
```sudo systemctl status fail2ban```  
  
### Database:  
  
![{51BB937C-8803-4183-B4D9-D1A5F3DBB41D}](https://github.com/user-attachments/assets/c8263209-67cd-4874-bef4-98957ef8a48b)  
  
### Management:  
  
![{04E0936B-C3C6-4C4C-8163-CFD8C66C06BD}](https://github.com/user-attachments/assets/2f49e1b7-94b0-4b51-aa9e-7b06400def1c)
  
### Apps:  
  
![{B8F473AF-AE6B-44EA-8807-264FC97201F4}](https://github.com/user-attachments/assets/8867504c-ed6f-4f8e-a9f3-301845da2085)  
  
### Backup:  
  
![{F2853357-D0AB-46F1-8B77-9AA3F62CCD73}](https://github.com/user-attachments/assets/03cb3de1-5fe5-46fd-80b2-2a4eb6015452)  
  
## Simulate failed SSH login attempts and verify Fail2Ban bans IPs  
  
![image](https://github.com/user-attachments/assets/8a59c9de-fdfd-4601-b7ed-9f0f2e631138)
  
![image](https://github.com/user-attachments/assets/8186d691-3f1e-4965-b94c-8a1b045ebc42)
  
![image](https://github.com/user-attachments/assets/8bfd8771-e2da-4613-a6da-43d42a202c39)
  

## Confirm fail2ban-client status shows SSH jail active and banning  
  
Command:  
  
```sudo fail2ban-client status sshd```   
  
  
### Mgmt:  
  
![image](https://github.com/user-attachments/assets/a4905dfc-9b85-49b5-9e1e-26bd6bbaf99f)
  
### Backup-a:   
  
![image](https://github.com/user-attachments/assets/210458f7-c7eb-4420-99d7-13609eeecbd8)
  
### Apps-a:  
  
![image](https://github.com/user-attachments/assets/851d5582-fd86-43b0-8df5-90c8066fd6e4)
  
### Database:  
  
![image](https://github.com/user-attachments/assets/d77c07ab-5dc0-4227-b23d-ad930d897a5f)
  



  

# Update all system packages across all assigned servers using Puppet  
  
We want to update our system packages automatically as it makes our servers more secure. Updates can include patches for new security vulnerabilities  
  
  
## Create a puppet module on the management server in the puppetlabs directory  
  
`sudo mkdir /etc/puppetlabs/code/modules/system_update` 
  
`sudo mkdir /etc/puppetlabs/code/modules/system_update/manifests`

  
![image](https://github.com/user-attachments/assets/52c038b8-cf3f-4c08-a9f7-7effcf324439)  
  
In the manifests directory create an init.pp file  
  
`sudo nano /etc/puppetlabs/code/modules/system_update/manifests/init.pp` 
  
![image](https://github.com/user-attachments/assets/45d7aa28-ecdf-4c8f-83fc-e2c4e075f059)
  
  
Then add this code to install 'Unattended Updates' which automatically updates packages  
  
```puppet
class system_update {

  # Step 0: Unhold important packages if held (e.g. initramfs-tools)
  ['initramfs-tools', 'initramfs-tools-core', 'initramfs-tools-bin'].each |String $pkg| {
    exec { "unhold_${pkg}":
      command => "/usr/bin/apt-mark unhold ${pkg}",
      path    => ['/usr/bin', '/usr/sbin'],
      onlyif  => "/usr/bin/apt-mark showhold | /bin/grep -q '^${pkg}'",
    }
  }

  # Step 1: Update APT cache
  exec { 'apt_update':
    command => '/usr/bin/apt-get update',
    path    => ['/usr/bin', '/usr/sbin'],
  }

  # Step 2: Upgrade all safe packages
  exec { 'apt_upgrade':
    command => '/usr/bin/apt-get upgrade -y',
    path    => ['/usr/bin', '/usr/sbin'],
    require => Exec['apt_update'],
  }

  # Step 3: Full upgrade including kernel, initramfs, etc.
  exec { 'apt_dist_upgrade':
    command => '/usr/bin/apt-get dist-upgrade -y',
    path    => ['/usr/bin', '/usr/sbin'],
    require => Exec['apt_upgrade'],
  }

  # Step 4: Explicitly force-upgrade critical packages if not already upgraded
  ['initramfs-tools', 'initramfs-tools-core', 'initramfs-tools-bin'].each |String $pkg| {
    exec { "force_upgrade_${pkg}":
      command => "/usr/bin/apt-get install -y --only-upgrade ${pkg}",
      path    => ['/usr/bin', '/usr/sbin'],
      require => Exec['apt_dist_upgrade'],
    }
  }

  # Step 5: Optional reboot if required
  exec { 'check_reboot':
    command => '/sbin/shutdown -r +1 "Reboot scheduled by Puppet due to system update."',
    onlyif  => '/usr/bin/test -f /var/run/reboot-required',
    path    => ['/usr/bin', '/usr/sbin', '/sbin'],
  }

}
```

  
![image](https://github.com/user-attachments/assets/0b725a20-e0fd-42e4-b752-358514b0ffd6)
  
  | **Command**                  | **Purpose**                                                                                           |
|-----------------------------|--------------------------------------------------------------------------------------------------------|
| `apt-get update`            | Refreshes the APT package index, including security repositories like `jammy-security`.                |
| `apt-get upgrade -y`        | Installs the latest versions of all installed packages that **don’t require dependency changes**; includes many security updates. |
| `apt-get dist-upgrade -y`   | Installs updates that **require installing/removing packages**, such as kernel updates, `initramfs-tools`, or security patches with new dependencies. |
|` **Reboot if required**  `    | If `/var/run/reboot-required` exists, a reboot is needed to fully apply updates (e.g., kernel/initramfs upgrades). |

  
  

<br>
<br>
  
## Tell Puppet to apply the system_update class when it configures each puppet node  
  
Add 'system_update' to the end of each node  
 
```/etc/puppetlabs/code/environment/production/manifests/site.pp``` 
  
![{46161FB3-F02B-4F11-BF22-6C4014EC4A47}](https://github.com/user-attachments/assets/1ba59664-7e07-4aac-a06e-29774115a06c)  
  
<br>
  
Check that the module works using this command  
  
```sudo puppet agent --test``` 
  
OR  
  
```sudo /opt/puppetlabs/bin/puppet agent --test```  
   
<br>

### Database:  
  
![{66D15180-FBA8-4580-92BF-D85A9F91FAFC}](https://github.com/user-attachments/assets/1d0f2594-2b27-4e8e-b654-c508671c8e84)  
  
### Backup:  
  
![{95BC1485-3117-4915-BE1C-1B6DF8BA7788}](https://github.com/user-attachments/assets/e541881a-e8e1-4bb3-a517-617fdf3e8c8b)
  
### Apps:  
  
![{66C710A9-63B5-4767-98EB-9AE131125D08}](https://github.com/user-attachments/assets/44b41ffd-6bff-493a-98ad-ae290da25f51)  
  
### Management:  
  
![image](https://github.com/user-attachments/assets/909753ff-a985-4a82-b6ae-96216c4f95fa)
  
  
### Verify that the servers are all up to date with the command  
  
```apt list --upgradable```
    
### Management:  
  
![image](https://github.com/user-attachments/assets/a69fedce-4002-429b-9d53-58572768bb1f)
  
### Apps:  
  
![{1CECAFCA-CD53-4E2E-8A3F-AC66F1181850}](https://github.com/user-attachments/assets/1af471c6-5208-40ce-9d4f-259ecb559f5c)  
  
### Database:  
  
![image](https://github.com/user-attachments/assets/9d03eb7c-1311-4600-8d91-a2556a98a1a5)  
  
### Backup:  
  
![image](https://github.com/user-attachments/assets/8f9f3dc4-bc3f-4515-9fe7-1f5f73fbbd62)  
  

# 🛡️ Harden SSH Settings Using Puppet 
  
Enhance system security by configuring SSH with stricter settings via Puppet  

## 🔒 Disable Root Login  
## ⏱️ Set a LoginGraceTime and maximum authentication attempts  
  

Create an SSH Hardening module using Puppet  
  
`sudo mkdir -p/etc/puppetlabs/code/environments/production/modules/ssh_hardening/manifests`  
  
`sudo nano/etc/puppetlabs/code/environments/production/modules/ssh_hardening/manifests/init.pp`  
  
```puppet
class ssh_hardening {

  # Disable root login
  file_line { 'Disable root login':
    path  => '/etc/ssh/sshd_config',
    line  => 'PermitRootLogin no',
    match => '^PermitRootLogin',
  }

  # Set login grace time to 30 seconds
  file_line { 'Set LoginGraceTime':
    path  => '/etc/ssh/sshd_config',
    line  => 'LoginGraceTime 30',
    match => '^LoginGraceTime',
  }

  # Set maximum authentication attempts to 3
  file_line { 'Set MaxAuthTries':
    path  => '/etc/ssh/sshd_config',
    line  => 'MaxAuthTries 3',
    match => '^MaxAuthTries',
  }

  # Ensure the SSH service is running and restarts on config changes
  service { 'ssh':
    ensure    => running,
    enable    => true,
    subscribe => File_line['Disable root login'],
  }

}
```
  
<br>
  
![image](https://github.com/user-attachments/assets/85c1e18c-69a1-474f-8b95-e1b05c3f0e15)
  
## Install the 'puppetlabs-stdlib' module
  
🔐 It lets you tweak specific lines in SSH config files using file_line without rewriting the whole file  
   
  
`sudo puppet module install puppetlabs-stdlib`  
  
### Add ssh_hardening to the site.pp file so it runs on the nodes  
  
![image](https://github.com/user-attachments/assets/05e93464-ec55-467c-a042-de2383d00928)
  
Apply the module to the nodes  
  
`sudo /opt/puppetlabs/bin/puppet agent --test `  
  
### Management:  
  
![image](https://github.com/user-attachments/assets/466753c4-9584-4314-bcbc-dd35b554c935)
  
### Backup:  
  
![image](https://github.com/user-attachments/assets/9ff3e030-266c-44f6-98e8-ba10b81028ce)  
  
### Database:  
  
![image](https://github.com/user-attachments/assets/c74a7c86-6591-4bde-ab94-dec8f500ad39)
  
### Apps:  
  
![image](https://github.com/user-attachments/assets/19572116-f390-4a78-8714-9064d1b84483)
  
<br>
<br>

## Check that SSH has indeed been hardened by viewing the sshd_config file  
  
`grep -Ei 'PermitRootLogin|LoginGraceTime|MaxAuthTries' /etc/ssh/sshd_config`
  
### Management:  
  
![image](https://github.com/user-attachments/assets/e03c893d-d330-4e19-968d-79a52f167d4d)
  
### Backup:  
   
![image](https://github.com/user-attachments/assets/564c3464-5e86-4062-ab78-cea3b7edaa27)
  
### Database:  
  
![image](https://github.com/user-attachments/assets/4e462ffb-003e-4bc5-8f5c-a760b1dc215f)
  
### Apps:  
  
![image](https://github.com/user-attachments/assets/dac2f093-a672-4cb3-ac19-709995017d3b)

<br>
<br>
  
# Ticket Reference:  
  
https://rt.dataraster.com/Ticket/Display.html?id=351  
  
<br>

# SSH Log Monitoring via Nagios (Puppet-Based)  
  
https://github.com/GriffinKat/group-a/wiki/Ticket-ID%23346:-System-Hardening-&-Patch-Management-Implementation  
  
<br>
<br> 
  
# 🎯 Troubleshooting Automatic Package Updates    
   
Some files were not updating on backup and db   
  
![image](https://github.com/user-attachments/assets/6ea79312-292b-49b5-975c-d980aee9b97d)

<br>
<br>
  
In the configuration file of Unattended Upgrades I uncommented some lines to allow it to not just update security packages  
  
`/etc/apt/apt.conf.d/50unattended-upgrades  `  
  

![{68AB81E1-6BF5-4E51-8812-C8996C61A411}](https://github.com/user-attachments/assets/0618cd7b-5520-497c-82c8-62e1bb7db6c5)
  
Uncommenting this line  
   
![{8004A0AB-59EF-43F6-AD48-B282F07CA413}](https://github.com/user-attachments/assets/d3ef0bb9-303d-46d9-b5c0-27463af873ef)

  
Also this line  
  
![{C9305EF6-8521-4EFF-B08A-543C63279DD0}](https://github.com/user-attachments/assets/6df04101-ee21-41d3-914c-5c9446def070)

I edited the init.pp file 

```puppet
class system_update {

  # Step 1: Update APT cache
  exec { 'apt_update':
    command => '/usr/bin/apt-get update',
    path    => ['/usr/bin', '/usr/sbin'],
  }

  # Step 2: Force upgrade of apt-utils
  exec { 'upgrade_apt-utils':
    command => '/usr/bin/apt-get install -y apt-utils',
    path    => ['/usr/bin', '/usr/sbin'],
    require => Exec['apt_update'],
  }

  # Step 3: Force upgrade of apt
  exec { 'upgrade_apt':
    command => '/usr/bin/apt-get install -y apt',
    path    => ['/usr/bin', '/usr/sbin'],
    require => Exec['apt_update'],
  }

  # Step 4: Force upgrade of libapt-pkg6.0
  exec { 'upgrade_libapt-pkg6.0':
    command => '/usr/bin/apt-get install -y libapt-pkg6.0',
    path    => ['/usr/bin', '/usr/sbin'],
    require => Exec['apt_update'],
  }

  # Optional reboot if required
  exec { 'check_reboot':
    command => '/sbin/shutdown -r +1 "Reboot scheduled by Puppet due to core package upgrade."',
    onlyif  => '/usr/bin/test -f /var/run/reboot-required',
    path    => ['/usr/bin', '/usr/sbin', '/sbin'],
  }

}
```
  
![image](https://github.com/user-attachments/assets/c957f0e6-37e5-44c5-9eff-90275d16dd64)    
  
After this I found that there was one update that hadn't applied to the backup app so I edited the init.pp file again to force it to update these packages  
  
```puppet
class system_update {

  # Step 1: Update APT cache
  exec { 'apt_update':
    command => '/usr/bin/apt-get update',
    path    => ['/usr/bin', '/usr/sbin'],
  }

  # Step 2: Force upgrade of core APT-related packages
  $packages_to_upgrade = [
    'apt',
    'apt-utils',
    'apt-transport-https',
    'libapt-pkg6.0',
  ]

  $packages_to_upgrade.each |String $pkg| {
    exec { "upgrade_${pkg}":
      command => "/usr/bin/apt-get install -y ${pkg}",
      path    => ['/usr/bin', '/usr/sbin'],
      require => Exec['apt_update'],
    }
  }

  # Optional: reboot if required
  exec { 'check_reboot':
    command => '/sbin/shutdown -r +1 "Reboot scheduled by Puppet due to core package upgrade."',
    onlyif  => '/usr/bin/test -f /var/run/reboot-required',
    path    => ['/usr/bin', '/usr/sbin', '/sbin'],
  }

}
```  
  
Finally this is the code that worked  
  
```puppet
class system_update {

  # Step 0: Unhold important packages if held (e.g. initramfs-tools)
  ['initramfs-tools', 'initramfs-tools-core', 'initramfs-tools-bin'].each |String $pkg| {
    exec { "unhold_${pkg}":
      command => "/usr/bin/apt-mark unhold ${pkg}",
      path    => ['/usr/bin', '/usr/sbin'],
      onlyif  => "/usr/bin/apt-mark showhold | /bin/grep -q '^${pkg}'",
    }
  }

  # Step 1: Update APT cache
  exec { 'apt_update':
    command => '/usr/bin/apt-get update',
    path    => ['/usr/bin', '/usr/sbin'],
  }

  # Step 2: Upgrade all safe packages
  exec { 'apt_upgrade':
    command => '/usr/bin/apt-get upgrade -y',
    path    => ['/usr/bin', '/usr/sbin'],
    require => Exec['apt_update'],
  }

  # Step 3: Full upgrade including kernel, initramfs, etc.
  exec { 'apt_dist_upgrade':
    command => '/usr/bin/apt-get dist-upgrade -y',
    path    => ['/usr/bin', '/usr/sbin'],
    require => Exec['apt_upgrade'],
  }

  # Step 4: Explicitly force-upgrade critical packages if not already upgraded
  ['initramfs-tools', 'initramfs-tools-core', 'initramfs-tools-bin'].each |String $pkg| {
    exec { "force_upgrade_${pkg}":
      command => "/usr/bin/apt-get install -y --only-upgrade ${pkg}",
      path    => ['/usr/bin', '/usr/sbin'],
      require => Exec['apt_dist_upgrade'],
    }
  }

  # Step 5: Optional reboot if required
  exec { 'check_reboot':
    command => '/sbin/shutdown -r +1 "Reboot scheduled by Puppet due to system update."',
    onlyif  => '/usr/bin/test -f /var/run/reboot-required',
    path    => ['/usr/bin', '/usr/sbin', '/sbin'],
  }

}
```
  
![image](https://github.com/user-attachments/assets/b3c9bfc1-00ab-4d3c-b976-6267f4836d74)  
  
  
