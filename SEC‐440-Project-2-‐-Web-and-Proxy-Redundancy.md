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
* commit; save