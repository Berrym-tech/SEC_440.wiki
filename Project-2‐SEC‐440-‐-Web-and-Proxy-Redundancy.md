# Project Plan

To start off this lab I want to configure my firewalls with a new Network adapter and, new High high-availability group and amend my Nat Destination and Source rules to allow the correct forwarding from the new network. 

Once this is done I want to move onto configuring the new HA (High Availability) servers. I need to configure the IP's using Netplan and then once I have internet I need to install Keepalived and haproxy.

After this is done I want to configure my Web02 server and to do this I need to give it internet and then install apache.
# Steps

The first step we need to take is to setup IOT on both our Vyos Firewalls. We need to start by adding a 3rd interface to each firewall as shown as below:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/14a008ce-a7f0-45eb-a1d0-e9c59276993d)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/c2b899ff-0585-4a71-80b3-0a81a75d2f73)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/19ac28ce-b83d-4442-9e14-0db1d7299812)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/955fefe0-2dfd-4167-848a-e431374cbd17)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/98896ea8-2139-4247-855c-0612c8609a30)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/56dcb683-20bc-4b04-b6fb-c84ee23015c3)
 
Repeat those exact steps for Vyos2. Once this has been done enter the following commands to configure the OPT interface

## Vyos01 Config

* set interfaces ethernet eth2 address 10.0.6.2/24
* set interfaces ethernet eth2 description OPT
* set high-availability vrrp group OPTgroup vrid 20
* set high-availability vrrp group OPTgroup interface eth2
* set high-availability vrrp group OPTgroup address 10.0.6.1/24
* set high-availability vrrp group OPTgroup priority 200
* set service dns forwarding allow-from 10.0.6.0/24
* set service dns forwarding listen-address 10.0.6.1
* set nat source rule 20 description "OPT to WAN"
* set nat source rule 20 outbound-interface eth0
* set nat source rule 20 source address 10.0.6.0/24
* set nat source rule 20 translation address masquerade
* set nat destination rule 10 translation address 10.0.6.10
* set nat destination rule 10 description "HTTP from Web01 from OPT"
* commit; save

## Vyos02 Config

* set interfaces ethernet eth2 address 10.0.6.3/24
* set interfaces ethernet eth2 description OPT
* set high-availability vrrp group OPTgroup vrid 20
* set high-availability vrrp group OPTgroup interface eth2
* set high-availability vrrp group OPTgroup address 10.0.6.1/24
* set high-availability vrrp group OPTgroup priority 100
* set service dns forwarding allow-from 10.0.6.0/24
* set service dns forwarding listen-address 10.0.6.1
* set nat source rule 20 description "OPT to WAN"
* set nat source rule 20 outbound-interface eth0
* set nat source rule 20 source address 10.0.6.0/24
* set nat source rule 20 translation address masquerade
* set nat destination rule 10 translation address 10.0.6.10
* set nat destination rule 10 description "HTTP from Web01 from OPT"
* commit; save

Now that we have our firewalls setup, we can move onto creating our Ha servers and our web02 server
## Ha1 Config

Follow the screenshots below to see how to setup the Ha1 config

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/22ae249d-e791-481d-8969-a872e65f41d6)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/5db271c5-fe4b-479e-99e9-19a5665a797c)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/378930ec-a90c-4c9d-abf9-4bfa39c392ad)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/4b45f279-69b5-41fe-be5d-b25ace4492c5)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/356fa232-731b-4d0e-9dc6-77e72ce317be)

Then I created an Admin user on the server to make my life easier

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/a67ddb80-9060-451c-b528-69be43de68a0)

After this was done I decided to move on and configure networking on my ubuntu server

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ef32d06f-0791-44ac-921e-d2308b9668bf)

Now that we have internet we can install HAProxy and configure it:

* Sudo apt install haproxy

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/8f9f495e-f7a1-46f5-b29a-aac189a0c153)

Next we need to run the command:

* nano haproxy.cfg to edit the config file

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/e6c4e401-e740-4788-a834-706b7d15939c)

I used this link to finish setting up HAProxy:

https://www.digitalocean.com/community/tutorials/how-to-use-haproxy-to-set-up-http-load-balancing-on-an-ubuntu-vps

After this was done, I followed this next link to help me with installing and configuring keepalived:

https://www.questioncomputer.com/how-to-install-and-lab-keepalived-on-ubuntu-20-04-and-rocky-linux-8-5/

Lastly here is what my keepalived.conf file looks like

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/08fa73ed-ff14-4ec4-b6ff-47dba162b0a9)

## Ha2 Config

Follow the screenshots below to see how to setup the Ha2 config

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ced7bab8-3eb4-47cb-826a-6d5d88de324b)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/e1883221-3bb0-43d9-b27e-60ce601891c9)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/7bcc02a5-1159-4b61-8f05-28675d010eea)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/bb42f685-581b-45a0-bfc9-8108fafcc7d2)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/67287856-cd5d-4089-af8e-c6530f701c40)

Then I created an Admin user on the server to make my life easier

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/54faa729-70a2-40d6-9659-80319b5d84cd)

After this was done I decided to move on and configure networking on my ubuntu server

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/4ed5e78f-d5ad-466d-954e-b04c31ecbccc)

Now that we have internet we can install HAProxy and configure it:

* Sudo apt install haproxy

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/18ee48de-b5fc-4088-b9d2-cf56943d32ec)

Next we need to run the command:

* nano haproxy.cfg to edit the config file

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/6c45020d-bc70-4c58-9d4c-7cbc990a848e)

I used this link to finish setting up HAProxy:

https://www.digitalocean.com/community/tutorials/how-to-use-haproxy-to-set-up-http-load-balancing-on-an-ubuntu-vps

After this was done, I followed this next link to help me with installing and configuring keepalived:

https://www.questioncomputer.com/how-to-install-and-lab-keepalived-on-ubuntu-20-04-and-rocky-linux-8-5/

Lastly here is what my keepalived.conf file looks like

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/2a7fc2d9-84b9-4f6f-8e96-0718d06c0aed)

## Web02 Config

Follow the commands and screenshots below to configure Web02:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/7566cc0e-8564-4e4c-8427-149f86b79b7c)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/160f7700-bb46-420f-a4fd-93a4717a424c)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ea591546-bfbc-4f99-abba-70c6e0a69bdf)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/33f03884-efbc-4c3f-b38a-9dfdf86bd273)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/5fc91b44-c90c-40f6-b0f6-792f03f13e44)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/402bdca6-3670-4549-81e4-69bd30eebe00)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/afeacf08-755a-4e7f-bf10-02e1e428fe1d)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/4f0d108c-8527-4143-8687-89557b3ea42e)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ace59822-7ebe-4bed-96a6-4657d148f6e7)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/5e4d5d20-3103-4fb3-8781-01fb6ad99779)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/8f3a04b1-a822-488d-a0ff-025f54f02be6)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/b91f3ff4-2717-4b8c-9f3a-efe41925100b)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ebcddfbf-4f7b-4a6a-8939-15dd5cfebf7c)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/8658d411-cd18-457f-8abb-55cb61b856b6)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/b2f0d646-77c3-4e80-8a5b-a95739475a39)

Lastly on Web02 you need to add the following firewall rules in order for everything to work

* sudo -i
* firewall-cmd --permanent --zone=public --add-port=80/tcp
* firewall-cmd --permanent --zone=public --add-port=22/tcp
* firewall-cmd --reload