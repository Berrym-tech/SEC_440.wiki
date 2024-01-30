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
* set nat destination rule 10 description 'HTTP to Web01 Via LAN'
* set nat destination rule 10 destination port 80
* set nat destination rule 10 protocol tcp
* set nat destination rule 10 inbound-interface 'eth0'
* set nat destination rule 10 translation address 10.0.5.100
* set nat destination rule 10 translation port 80
ping 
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
### Vyos01

* set high-availability vrrp group MASTER
* set high-availability vrrp group MASTER vrid 151
* set high-availability vrrp group MASTER interface eth0
* set high-availability vrrp group MASTER address 10.0.17.101/24
* set high-availability vrrp group MASTER priority 200
* set high-availability vrrp group LAN
* set high-availability vrrp group LAN vrid 10
* set high-availability vrrp group LAN interface eth1
* set high-availability vrrp group LAN address 10.0.5.1/24
* set high-availability vrrp group LAN priority 200
* commit save

### Vyos02

* set high-availability vrrp group MASTER
* set high-availability vrrp group MASTER vrid 151
* set high-availability vrrp group MASTER interface eth0
* set high-availability vrrp group MASTER address 10.0.17.101/24
* set high-availability vrrp group MASTER priority 100
* set high-availability vrrp group LAN
* set high-availability vrrp group LAN vrid 10
* set high-availability vrrp group LAN interface eth1
* set high-availability vrrp group LAN address 10.0.5.1/24
* set high-availability vrrp group LAN priority 100
* commit save

## Workstations (Servers)
### Xubuntu-WAN
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/8f5f78bb-0236-462e-a087-e789b6114144)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/e4e5720d-483c-46af-b468-d4cfc55d6849)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/d4696a8c-e984-4c94-a9f5-6496b909528d)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/d0e5fea5-fa42-456a-a25d-97fe76c39c91)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/e3caca70-8ecb-481d-b85d-8bddbac40dc6)

### Xubuntu-LAN
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/fc029a33-dd90-4b9b-84f5-c66dc0b4151f)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/eb7eb057-1876-46ad-88f5-55b180a05f3a)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/6b3a652f-eb35-4608-abea-2c1a04705ad8)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/84d8a8b3-2d62-47cd-816c-b9c53be20c3e)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/3f1a2c14-d875-4d61-bda7-ea8ec8c324a0)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/f2d80206-6359-44b2-b16c-a8a703b39ae5)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/258d3551-f7d4-44b9-887a-53b777f350c9)

## Web Server (Apache)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/93d972f0-f709-49ce-938e-6a292f9d5adb)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/7923c21a-12e1-4dfb-ae52-d90325a3cef5)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/75092960-c9d9-40ed-87cd-822c8345da2d)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ce091e6a-87ce-4dd7-b17e-387f53622ac3)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ded02807-fabe-40d7-b2e1-6124791cf40b)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/84ed7aea-9e1e-4942-a2a4-6b3175dcf76f)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/94551186-16c5-468b-8e5e-0b618ef8d14a)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/0db3bbee-dc48-4239-b0be-029d76010873)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/0f4c110c-8d4e-4cea-830b-45f5bd55ebc4)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/634c0a85-9572-4412-8a4c-14ad58e51c59)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/caa66d0b-3e71-4305-88ab-ca3393eb4635)

### Disable root ssh login and setup MFA

I followed this link on how to disable SSH logons from root:

https://www.a2hosting.com/kb/getting-started-guide/accessing-your-account/disabling-ssh-logins-for-root/#Step-2.3A-Disable-SSH-logins-for-root

After this was done I used these links to help me setup MFA for SSH:

https://www.a2hosting.com/kb/getting-started-guide/accessing-your-account/enabling-two-factor-authentication-for-ssh/
https://www.ezeelogin.com/kb/article/how-to-install-google-authenticator-on-centos-ubuntu-323.html


# Reflection

For this project, we had to configure a redundant network where we had 2 Firewalls where no matter what happened to one of them, the other would make it so that there was no downtime. To do this we had to configure both firewalls the same but with different IPs. Once the firewalls were configured properly and could connect to the internet, we had to configure them both with High-Availability which would make it so that they could have the same IP and one would be seen as a backup while the other would be seen as the master node. With this setup we could give our VM's IP addresses on the High-Availability IP Subnet and that way it could always get internet. With this in mind, I only ran into a slight problem while setting up DNS for the Firewalls 