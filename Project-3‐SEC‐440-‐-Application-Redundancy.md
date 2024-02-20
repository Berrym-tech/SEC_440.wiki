# Steps

The first steps we need to do are a basic configuration of our 3 new VM's (u1, u2, u3).

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/084aab8b-bcb1-4f4d-ba65-65872b9dbee8)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/3e01829b-67d2-4042-a3c4-0456fadf9516)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/b506b5aa-dac4-4869-b944-4cedbb29f3ff)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/4ca35dd1-872c-49a6-a336-fa838c7d9f41)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/e619f74f-ffc1-4640-8fc6-17637e7619bb)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/af501728-3789-435c-b68c-abd21ea1bee0)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/975aca2c-0f8b-4488-8092-49e06d444b65)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/268db95d-955a-40b0-9d06-429023599330)

Repeat these steps for all the new VM's (u1, u2, u3). After you have repeated this on all 3 follow the config steps below:

## U1 Setup

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/35ee7aa2-3125-4238-af5e-283597b22073)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/e3d382ca-de9c-4d58-9280-86f2d4506514)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/c31a8456-1f0f-4a0b-acd0-4769ffecf3e6)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/eba7ecdd-f4c5-4057-960f-db3ae0daecc3)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/444ef70b-bb40-4bef-bfc3-b8e0da568bbb)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/da663993-3802-4e20-b770-33f1b137bed2)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/18e907d0-fe9d-4008-bc8b-d3d53b125595)

## U2 Setup

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/dd0de989-c3db-482a-b66e-7f5e60e292dc)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/cf0c9f1d-d3b9-4a36-bf29-e9befc4f0ff9)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/85adb8ba-0771-4559-b93f-891b2c55503c)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/b99aced6-6d13-405e-8246-5a077944c138)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/444ef70b-bb40-4bef-bfc3-b8e0da568bbb)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ea762b65-c20f-41e1-9df4-a209414ae986)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ea29767b-6f33-4ce2-8a54-64491c488db0)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/a38d7f06-1954-419c-8549-8e76a574a7f8)

## U3 Setup

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/2ede355d-5493-4794-b36b-adc20514a990)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/d15b0c61-40cd-418f-9cb1-b403053593d7)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/7e585219-9498-4f92-801e-c0da536f77c7)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/585fe4ee-a9f6-4fe8-8d1f-eda4ea5943b0)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/444ef70b-bb40-4bef-bfc3-b8e0da568bbb)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ee44df15-d9bf-43a8-9db5-43157ad377ca)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/82b314c0-025a-486e-9480-e1892c35c023)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/9da4eb7c-f498-47cf-b952-f992babd3beb)


## After Config of DB Server Cluster

After you have setup your cluster and everything is working run the secure installation on the Master DB server. For me this is on U1.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/c5d9f9f2-9897-44d3-83dc-a73526299ec3)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/243407fd-faee-4efb-af95-678ddec5e475)

After this I set a God user in the database:

sudo mysql -u root -p
CREATE USER 'maxwell-adm'@'%' IDENTIFIED BY '(password goes here)';
GRANT ALL PRIVILEGES ON *.* TO 'maxwell-adm'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;

After I set this I load balanced my cluster.

## Load Balancing Cluster

To do this log into root on both your HA servers and enter the haproxy.cfg file

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/50592cda-761f-40fc-b293-15c71c1ec269)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/40a93b44-0b03-4fb9-be39-b52296c799d4)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/e7edfc64-f5dd-44a6-b4c6-d67814fb05cf)

## Tiered Web Application

For this I ran this command on both my web servers:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/9685a1e6-ca09-4e88-ad6a-5d29686075ed)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/63c532cf-dd8b-4fc4-ae57-82212e30f7dc)

After this ran I needed to run this command on both Web Servers

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/587261d0-b70e-4a30-bdb8-01ab62571d7a)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/b49469aa-d510-4762-9d8f-6068ab0eb7b6)

Once these commands ran I needed to restart apache:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/9a497df5-b6ed-4dcd-aaf9-4287758f8862)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/0d920486-7078-42aa-a3b9-26087667c2f9)

After Apache restarted, we need to create a php file

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/937e4485-8fe7-4c98-b623-137505e1743f)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/4c81a344-b71d-4804-91a9-710fd0031254)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/de03dd40-6356-4466-af35-b266e776551d)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/afac9795-3316-46a9-97ee-a95a4e02037e)

After this is done restart apache then go to Xubuntulan and navigate to http://yourwebip/info.php and you should see something similar to this:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/df8692d8-998a-4e55-832a-5a2bc6c63ebb)

## Troubleshooting

Comment out Bind Address on the 50-Server.cnf file on each VM

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/d66de29b-7b46-40bc-926d-de4b5d3742ea)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/8553512c-65c7-4fb2-b8e5-9a42944e7f69)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/9b835a49-52ac-4e74-8509-56f1f2f5de00)
