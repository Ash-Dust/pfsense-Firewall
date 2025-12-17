Topology:
<img width="898" height="370" alt="image" src="https://github.com/user-attachments/assets/211816a6-3ab1-403a-9cd9-5d2c0b737e21" />


This is pfsense screen after successfully installation:
<img width="868" height="416" alt="image" src="https://github.com/user-attachments/assets/6ccdba5e-b6a7-4b82-bcc6-c863d8679823" />

This firewall will be the gateway for our model. Currently, I set the IPs of network as below:

WAN: 192.168.15.129/24 - 
LAN: 192.168.51.5/24

This is the DVWA(Web Server) IP configuration:
<img width="1013" height="474" alt="image" src="https://github.com/user-attachments/assets/586b55d8-15ce-46d3-9be4-7b1b065741d2" />
The IP address will be 192.168.51.129 to connect to Firewall

Checking the connection between these machines

Ping from DVWA to firewall:
<img width="741" height="229" alt="image" src="https://github.com/user-attachments/assets/f0d80945-6444-42ef-b41a-765ea6e65a0c" />

Ping from Firewall to DVWA:
<img width="863" height="201" alt="image" src="https://github.com/user-attachments/assets/818984b4-c5bf-4729-8735-fb8826ac2488" />

I would use my host machine to control the firewall (in real-world this should be manage by a admin computer in LAN network)
<img width="1190" height="588" alt="image" src="https://github.com/user-attachments/assets/50aa0edc-e5ed-4123-9ba5-1293ae261aec" />

Also, use Package Manager to Suricata in order to create custom rules
<img width="1142" height="464" alt="image" src="https://github.com/user-attachments/assets/0b3d3feb-4c90-45ec-a070-d1930079a74f" />

Attacker configuration (WAN):
<img width="954" height="429" alt="image" src="https://github.com/user-attachments/assets/226f9b65-8fdc-4210-ae89-59d38e1684ee" />

Connect to Web Server:
<img width="1363" height="593" alt="image" src="https://github.com/user-attachments/assets/53cac520-3cfe-4be0-a966-9120498a64ca" />

