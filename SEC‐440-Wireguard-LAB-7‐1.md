# Deliverables

# Steps

The first step is to make a new Ubuntu instance

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/0b29ad34-64c5-4086-a444-0a6c2ab9def2)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/b8ac38c5-c284-4032-87e1-fd5e6118f01e)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/8cda70bd-8017-4c99-890c-23968aceb68d)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/56b0117b-6054-41be-ab84-642cd3c9226a)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/144fc754-7d9a-42f5-b55f-688e3705e139)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/d0a88321-289b-437f-b4d1-5dc0846c7dc1)

Once the instance has launched, ssh into it via Xubuntu-Lan

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/a32fa685-9bd0-461c-8fb6-17c82fdd1eea)

Next run an update command and install wireguard on both computers

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/3cf1cbcf-2bfa-4451-bde5-331d93bfb09a)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/a9c6c4d7-cf6d-49a0-8abd-9f567ec4c4b6)

Next I elevated both accounts to root and went to the /etc/wireguard folder

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/76df15cc-f9f3-489d-a102-a04dee5fdfd8)

I then ran the wg genkey commands on both to generate a key. After this is done I had to start setting up the configurations for wireguard

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/d40dec68-0206-45fe-99f9-7941027da438)

After this was done I created a wire.conf file using the touch command and filled it in with the following

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/136ee3cd-eb51-4740-8655-087990500a13)

For the [Peer] Section on both I used the public key for the opposite server. For example I used my Ubuntu-LAN's public key on my AWS server and vice versa. After the configuration is complete, amend the security group in AWS to allow all ICMP traffic and to allow UDP inbound on port 51900

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ea073dd3-787f-48af-916e-2517a84b0864)




