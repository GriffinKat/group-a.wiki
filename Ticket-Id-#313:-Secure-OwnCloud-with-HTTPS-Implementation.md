OwnCloud is using HTTP, this exposes user credentials. We need to change the certificate it uses to HTTPS  
  
We can use a tool called LetsEncrypt to change the certificate and cron jobs to make sure it renews after 90 days when the certificate expires  