# Deliverables


# Steps
## Update Net Adapters
### VYOS 1
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/67b6ab91-fc96-49d5-a291-c4052ed374c2)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/357ab591-959a-4999-a088-b644d9d28440)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/a9f24626-ecf0-473d-a5ab-ed7950a822c7)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/8372eb0a-7827-4538-bc1d-5978df550755)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/30b3618b-bfa6-42a9-9c5e-2fcd0c5e8b9d)

* Config
* show interfaces
* set interfaces ethernet eth0 address 10.0.17.11/24
* set interfaces ethernet eth1 address 10.0.5.2/24
* set interfaces ethernet eth0 description Maxwell-WAN
* set interfaces ethernet eth1 description Maxwell-LAN
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* set system name-server 10.0.17.2
* set system host-name Maxwell-vyos01
* commit save

### VYOS 2
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/08ae85f5-e93e-4583-ae2c-060b404d314b)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/01d3dea9-9cbc-43ee-affa-c61f5f0f2f56)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/940df2ff-8285-4662-b8fd-6cd85f84bbc0)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/0552afe5-858b-47d0-af91-567159c3607d)

* show interfaces
* set interfaces ethernet eth0 address 10.0.17.71/24
* set interfaces ethernet eth1 address 10.0.5.3/24
* set interfaces ethernet eth0 description Maxwell-WAN
* set interfaces ethernet eth1 description Maxwell-LAN
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* set system name-server 10.0.17.2
* set system host-name Maxwell-vyos02
* commit save

## VYOS Config
## Workstations (Servers)
## Web Server (Apache)
## SSH MFA on Web01

# Reflection