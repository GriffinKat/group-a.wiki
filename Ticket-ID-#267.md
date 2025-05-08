## Lab 9.1: Setting Up Metric-Based, Event Monitoring System
## Prometheus and Grafana



![image](https://github.com/user-attachments/assets/c450255e-c6f6-4d39-8b2e-1949daa9d504)

![{2E972212-9701-406D-9E3C-8653A3A88FF2}](https://github.com/user-attachments/assets/dd739b6e-527e-4d33-b402-25df38c67738)
![{28399BE8-EBA9-40A5-BA1D-C6BDC3F8C769}](https://github.com/user-attachments/assets/1aeb57a0-5337-468d-8384-1468f444f63c)
![{84404A0B-631F-44C2-8A64-690D298445A7}](https://github.com/user-attachments/assets/cff5dd08-fe20-4fe5-9f7b-fd5cfa787832)

Go to http://13.75.177.126:9090/targets?search=
![{88A14E75-FB4E-46DD-9723-A0FE572C9F06}](https://github.com/user-attachments/assets/9523efb5-5603-41d8-bbc3-71ec8da40060)

Type in this command 

wget https://github.com/prometheus/node_exporter/releases/download/v1.9.1/node_exporter-1.9.1.linux-amd64.tar.gz

![{C7C18283-39FE-4170-92F1-946B663F7FC9}](https://github.com/user-attachments/assets/446945df-2c25-4cec-9d50-47763456aaa8)

Extract the downloaded tar file
![{377551E7-DE26-4C98-ADCE-6A465A2C2103}](https://github.com/user-attachments/assets/e026f037-a0b5-46c2-899c-60f793fc16db)

Node_exporter needs a service file to manage the exporter service, it is very similar to the prometheus one and is located in   
  
`/etc/systemd/system/node_exporter.service`
  
![image](https://github.com/user-attachments/assets/2ce8758c-ae08-41f6-946a-cc5e8537bf4f)


  
After the service file has been created the system need to reload and restart. Enter the following commands  
  
`sudo systemctl daemon-reload`  
`sudo systemctl start node_exporter`  
  
  
After a restart it can be tested using the command  
  
`sudo systemctl status node_exporter`  
  
![image](https://github.com/user-attachments/assets/ac3d2d8e-33d0-4236-9157-89a32018e14b)

  
You can then go to  
  
`http://13.75.177.126:9090/targets?search=`  

If you look under `Status ` then `Targets `you should see both systems running  

![image](https://github.com/user-attachments/assets/5cd19ffc-b481-40f4-8d16-c6f6832b9b42)

  
## Adding the Rule Groups to Your Prometheus Configuration  

In the directory with the prometheus.yml file 
  
`/usr/local/bin/`  
Create two new files, rule1.yml and rule2.yml  

![image](https://github.com/user-attachments/assets/83afe841-5293-472c-99c2-09d22c9e9867)  
  
Add Rule Group One to Rule1.yml  
![image](https://github.com/user-attachments/assets/08e2cd2f-5a64-4bf3-b62e-ef2704e21e18)  

Add Rule Group 2 to Rule2.yml  

![image](https://github.com/user-attachments/assets/b9976c5e-1ea4-4527-9e74-5081daf9e354)

  
sudo ./promtool check rules rule1.yml

![image](https://github.com/user-attachments/assets/45099639-cb30-4e83-8780-3d59fd576619)

