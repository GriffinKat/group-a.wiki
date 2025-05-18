OwnCloud is using HTTP, this exposes user credentials. We need to change the certificate it uses to HTTPS  
  
We can use a tool called LetsEncrypt to change the certificate and cron jobs to make sure it renews after 90 days when the certificate expires  
  
First we have to install certbot on our system  
  
I used this tutorial  
https://certbot.eff.org/instructions?ws=apache&os=snap  
to install certbot  
  
First you must select the software and package manager you are using, we are using Apache and Snap  
  
In order to ascertain if you are using pip or snap on Ubuntu you run the commands  
  
pip --version  
and  
snap version  
  
![image](https://github.com/user-attachments/assets/73d26d70-0cb3-49de-a24b-29fa0d0df007)

  
We know we are running Apache based on the doumentation  
  
![{1653947C-ACAE-4698-B781-082354DC5B66}](https://github.com/user-attachments/assets/613b92eb-d9f3-4c83-b164-b2a725d9e539)
  
![{F2B7294C-3202-41EA-8085-26340CCA3F68}](https://github.com/user-attachments/assets/041a9133-da69-4df6-a449-172797dad1e5)  
  
  
  
Now our system is ready to install certbot, put this command into the command line  
  
`sudo snap install --classic certbot `   
  
![{7EF9E2A6-4842-44C4-9BE2-DE5E41E3FB9D}](https://github.com/user-attachments/assets/ba157fc5-628c-42f3-8a26-6ae8a2a52c68)
  
We need to check that certbot can be run using the command:  
  
`sudo ln -s /snap/bin/certbot /usr/bin/certbot`  
  
![{963439BA-CB53-4E0B-A233-9D56BDBB0190}](https://github.com/user-attachments/assets/37f1b5df-f82d-4986-a6b9-7d5c17456357)  
  
To make sure that certbot automatically renew run the command  
  
`sudo certbot renew --dry-run`  
  
![{30EBBAFA-6C8B-49B1-88C0-C89952EE9138}](https://github.com/user-attachments/assets/afd838c9-3fea-436e-b9fa-68eee4c096fa)




  


  


  

