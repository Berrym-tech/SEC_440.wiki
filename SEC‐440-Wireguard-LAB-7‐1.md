# Deliverables

Deliverable 1: 

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/d769afe7-e7f8-497d-8051-5cd83faf4fc4)

Deliverable 2:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/86bf4eef-84d6-4ad6-93d8-cbe8b5e7892a)

Deliverable 3:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/095be8a3-3e99-475c-9861-1a30883d1712)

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

After everything is setup and configured I tried using ssh to get into my Xubuntu-LAN VM from my AWS VM.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/d263cd09-50f0-46e9-8e3b-2e0f7451a1f5)

When this was all done I moved onto installing apache on the AWS-Ubuntu server. This was done in root and I ran the command apt-get install apache2

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/166ed5b1-6402-40d5-9e73-0981b6045c7f)

After Apache was installed, I made a new html file under the /var/www/html folder location and gave everyone read permissions using chmod 644 index.html

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/74abf467-3211-4152-90e6-ca429f6f4d60)

I also changed the listening port from 80 to 8080

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ac57642e-8331-45b5-8b8a-e4e9addce244)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/01a87474-f0ac-4937-94e3-0d6e15679ffb)

After this was complete I edited the wg0.conf file and added the following

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/90366f8c-5d68-480c-be90-af5ab205dde9)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/c94f3c3c-ffda-4b81-bcb2-fae66875d724)

# Reflection

This lab gave me little trouble and was very straight forward. The only problem that I ran into was with the last portion of forwarding the Xubuntu-Lan interface to AWS. I just had my interfaces a bit screwed up and needed to change them to the correct interfaces. Once this was done everything was working perfectly.
