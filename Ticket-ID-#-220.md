# Expand Nagios Monitoring with Puppet  

Go to  
   
/etc/puppetlabs/code/modules/nagios/manifests  
  
![image](https://github.com/user-attachments/assets/2ba231e5-d45b-476b-8727-98b4c8f55e50)

  
In the config.pp file copy and paste this block of code so there is a Nagios host to monitor each server   
  


  nagios_host { 'apps-a': _<Edit here so there is one block each for 'apps' 'backup' and 'mgmt'_  
    target               => '/etc/nagios4/conf.d/ppt_hosts.cfg',  
    alias                => 'apps', _< Edit here too _  
    check_period         => '24x7',  
    max_check_attempts   => 3,  
    check_command        => 'check-host-alive',  
    notification_interval => 30,  
    notification_period  => '24x7',  
    notification_options => 'd,u,r',  
    mode                => '0444',  
  }  
  
![image](https://github.com/user-attachments/assets/3bbb6d78-5eba-4bff-84e8-0dc4f87692d3)


 # Define a Nagios host to monitor the application server  





Check Nagios status here and click 'hosts'

http://13.75.177.88/nagios4/

![image](https://github.com/user-attachments/assets/7cab6d4d-cfbd-49c7-8b52-4280e5fc811c)

- Validate Nagios configuration:   
`sudo nagios4 -v /etc/nagios4/nagios.cfg  `
  
- Check Nagios logs:   
`sudo tail -n 50 /var/log/nagios4/nagios.log ` 
  
- Verify file permissions:  
`sudo chown -R nagios:nagios /etc/nagios4 ` 
  
