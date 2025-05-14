# Lab 9.1: Setting Up Metric-Based, Event Monitoring Systems, Prometheus and Grafana  
  
We want to set up Prometheus and Grafana on our system so that we can view detailed metrics on a GUI  
  
  
## Step 1: Configure Prometheus  
  
### 1. Download and Run Prometheus  
Run this command to download the tar file (It should be a single line)  
  
`wget https://github.com/prometheus/prometheus/releases/download/v2.53.4/prometheus-2.53.4.linux-amd64.tar.gz`  
  
  
Unpack the tar file and move into the extracted directory:  
  
  
`tar -xvf prometheus-2.53.4.linux-amd64.tar.gz  `  
  
`cd prometheus-2.53.4.linux-amd64  `
  
Once in the prometheus directory we can review the configuration file, prometheus.yml  
  
  
![image](https://github.com/user-attachments/assets/87aa604f-ebb5-481f-8de6-cc96aa2fff95)  
  
![image](https://github.com/user-attachments/assets/ca33728e-a3c3-474a-aa6f-7e7cfb709962)    
    
Close the configuration file and start Prometheus with the following command  
  
`sudo ./prometheus --config.file=prometheus.yml`  
  
![image](https://github.com/user-attachments/assets/a56da874-8546-4d91-a82e-3d39d081823a)  
  
You can access the Prometheus UI by going to this URL  
http://13.75.177.126:9090  
  
![image](https://github.com/user-attachments/assets/02effb86-8241-4547-b600-d3aa5004d1f2)  
   
  
### 2. Create a Systemd Service for Prometheus  
  
To manage Prometheus as a service, create a systemd unit file  
  
  
  
From your Prometheus directory, copy Prometheus files to  
  
`/usr/local/bin/prometheus`  
  
![image](https://github.com/user-attachments/assets/50e21d45-aa6a-4d83-8e55-df3075aff406)  
  
Create a service file at   
  
`/etc/systemd/system/prometheus.service`  
  
![image](https://github.com/user-attachments/assets/502c2ada-0030-4e2f-a004-b81a8ac641fd)  
   
[Unit]  
Description=Prometheus  
After=network.target  
  
[Service]  
User=prometheus  
Group=prometheus  
ExecStart=/usr/local/bin/prometheus/prometheus \  
--config.file=/usr/local/bin/prometheus/prometheus.yml \  
--storage.tsdb.path=/var/lib/prometheus/data \  
--web.console.templates=/usr/local/bin/prometheus/consoles  
RestartSec=5s  
  
[Install]  
WantedBy=multi-user.target  
  
  
### Creating a writable directory for Prometheus data  
  
By default, it uses ./data/ (relative to where you run it).  
Create the directory in  
  
`/var/lib/prometheus`  
sudo mkdir -p /var/lib/prometheus/data

   
Make sure you set appropriate ownership  

`sudo chown -R prometheus:prometheus /var/lib/prometheus`  
  
Reload systemd, start Prometheus 
  
`sudo systemctl daemon-reload`  
`sudo systemctl start prometheus`  
`sudo systemctl status prometheus`  
    
![image](https://github.com/user-attachments/assets/25e03bbb-3b86-486e-b075-ae59def9bb7c)

  
Use this command to then check the status of Prometheus  
  
`sudo service prometheus status`  
   
 ![image](https://github.com/user-attachments/assets/cec7e13f-d582-4b6e-9fc8-e099103c6501)
  
### 3. View Prometheus Web Interface

To access the Prometheus dashboard, go to  
  
http://13.75.177.126:9090/targets?search=  
  
![{88A14E75-FB4E-46DD-9723-A0FE572C9F06}](https://github.com/user-attachments/assets/9523efb5-5603-41d8-bbc3-71ec8da40060)  
  
In the above image we can see the target but in order to see data about the target we need to go to 'Graph' from the navbar then we can select either 'Table' and enter something like  
   
`promhttp_metric_handler_requests_total`  

in the text box then select 'Execute' to see a summary of collected data for the selected metric   
   
![image](https://github.com/user-attachments/assets/6eeca6de-ec44-4754-a0ab-4ef6728ec273)   
  
  
Selecting the Graph tab will plot how this metric has changed over time  
  
  
![image](https://github.com/user-attachments/assets/c55c48e8-64fc-493c-88bf-49987b6448eb)
    
  
  
  
## Step 2: Configure Node_Exporter  
  
For Prometheus to get data from a target the target needs a service that provides data on request, you can find this in the /metrics URL. To create the service that supplies the data we'll use Node Exporter.  

1. We can download Node Exporter using this command all on one line  

wget https://github.com/prometheus/node_exporter/releases/download/v1.9.1/node_exporter-1.9.1.linux-amd64.tar.gz  

![image](https://github.com/user-attachments/assets/e7fd65aa-aba1-4fb5-80c8-01061117d7f6)

2. Extract the downloaded tar file  
  
![{377551E7-DE26-4C98-ADCE-6A465A2C2103}](https://github.com/user-attachments/assets/e026f037-a0b5-46c2-899c-60f793fc16db)

Node_exporter needs a service file to manage the exporter service, it is very similar to the prometheus one and is located in   
  
`/etc/systemd/system/node_exporter.service`
  
![image](https://github.com/user-attachments/assets/2ce8758c-ae08-41f6-946a-cc5e8537bf4f)


  
3. After the service file has been created the system need to reload and restart. Enter the following commands  
  
`sudo systemctl daemon-reload`  
`sudo systemctl start node_exporter`  
  
  
After a restart it can be tested using the command  
  
`sudo systemctl status node_exporter`  
  
![image](https://github.com/user-attachments/assets/ac3d2d8e-33d0-4236-9157-89a32018e14b)

  
4. You can then go to  
  
http://13.75.177.126:9090/targets?search=

If you look under `Status ` then `Targets `you should see both systems running  

![image](https://github.com/user-attachments/assets/5cd19ffc-b481-40f4-8d16-c6f6832b9b42)

  
## 5. Adding the Rule Groups to Your Prometheus Configuration  

In the directory with the prometheus.yml file 
  
`/usr/local/bin/`  
Create two new files, rule1.yml and rule2.yml  

![image](https://github.com/user-attachments/assets/83afe841-5293-472c-99c2-09d22c9e9867)  
  
Add Rule Group One to Rule1.yml  

![image](https://github.com/user-attachments/assets/957ed73d-53a5-4155-9d69-7477c74e228d)
  
Add Rule Group 2 to Rule2.yml  
I got stuck here because I didn't indent the 'alert' line twice  
  
![image](https://github.com/user-attachments/assets/8ef7c6cf-09e8-4cf6-9a66-fe3d286f9eb1)

To check the rules are running correctly run the command below, you need to direct the command to the prometheus folder and then promtool  
  
`sudo ./prometheus/promtool check rules rule1.yml`  

![image](https://github.com/user-attachments/assets/45099639-cb30-4e83-8780-3d59fd576619)  

`sudo ./prometheus/promtool check rules rule2.yml`  
  
![image](https://github.com/user-attachments/assets/20e7638f-035a-48d4-b1c2-e844ba8df844)
  
## Step 3: Setting up Grafana  
  
Grafana is a dashboard view that helps us to visualize metrics data  


1: Install Grafana  
  
First, install required dependencies and Grafana.  
  
  
`sudo apt-get install -y apt-transport-https software-properties-common`  
  
Add Grafana GPG key  
  
`sudo wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -`  
  
  
  
2. Add Grafana APT repository  
  
`sudo echo "deb https://packages.grafana.com/oss/deb stable main" \`  
`| sudo tee -a /etc/apt/sources.list.d/grafana.list`  
   
  
3. Update package list  
  
`sudo apt-get update`  
  
4. Install Grafana  
  
`sudo apt-get install grafana`  
`sudo systemctl start grafana-server`  

### Start and Enable Grafana  
  
Enable and start the Grafana server to run it immediately and on boot.  
  
`sudo systemctl enable --now grafana-server`  
`sudo systemctl start grafana-server`  
  
![image](https://github.com/user-attachments/assets/9b3357b0-d937-4a5e-bc19-0e8398f1787f)
  
`sudo systemctl status grafana-server`  
`:sudo ufw allow 3000/tcp`  

  
![image](https://github.com/user-attachments/assets/1348f402-d71e-450e-b579-163941238ab3)  
  
Grafana will now be accessible at 

`http://13.75.177.126:3000/?orgId=1&from=now-6h&to=now&timezone=browser` 
   
  
### Configure Grafana with Prometheus and add Prometheus Data Source  

After logging into grafana with the default password select 'Add your first data source'  
![image](https://github.com/user-attachments/assets/920a0d2d-3c86-48a5-86a8-02eab7f07bef)  
  
Then select 'Prometheus'
![image](https://github.com/user-attachments/assets/c0b098fa-6a4c-4683-ab3a-e225ae7836d3)

Set the server IP to be the backup server IP  
  
`http://13.75.177.126:9090  `  
  
![image](https://github.com/user-attachments/assets/2e83a1b3-e92e-4664-b64e-547644747ad0)

Click 'Save and Test' at the bottom of the page  
![image](https://github.com/user-attachments/assets/3ea5551f-7125-4f5b-a28a-3b4d652bf354)  
  
![image](https://github.com/user-attachments/assets/d230e27c-6e7f-4588-800c-6768e9ded6ee)  
  
Go to the home page and select the + to the right of the screen, then click Import Dashboard  
  
![image](https://github.com/user-attachments/assets/32ac5aad-ae62-4aa4-860d-57c0f9754cd2)
  
Enter the dahsboard ID  
![image](https://github.com/user-attachments/assets/2b7e83f4-14a3-4f5b-8d85-a50f25f205b3)
  

Select Prometheus as the data source  
![image](https://github.com/user-attachments/assets/b854289d-5e3c-4c9f-bf8b-56874ea76a5d)
  
Then click import  
  
Check that Node_exporter is up at 
  
http://13.75.177.126:9090/targets?search=  
  
![image](https://github.com/user-attachments/assets/98ac0361-1b71-402a-a851-87c3931328be)  
  
You should now see information on the Grafana dashboard  
  
![{692F433E-3004-433F-A0AE-2B56DE54DA8F}](https://github.com/user-attachments/assets/124988bb-be1d-4696-babd-e00544ae6e67)
  
I had some issues getting information to show up on the dashboard I had put the rules files outside the Prometheus folder  

