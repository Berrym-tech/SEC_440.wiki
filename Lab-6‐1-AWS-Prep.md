# Deliverables

Deliverable 1:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/cf957e83-9abe-4d61-8a3d-15f0dbbba10d)

Deliverable 2:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/466b6685-9290-4b2c-96ec-3a434211ff89)

Deliverable 3:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/0fdb3ed5-51ea-4635-86bc-d3de273a4e8b)

Deliverable 4:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/6b82bfba-f679-4f88-a28e-dad2b27f1735)

Deliverable 5:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/82ec72f5-4a0f-42a0-b3ce-77134d04e33e)

Deliverable 6:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/860465ce-45a3-4443-af4f-3a8d9f80d404)

Deliverable 7:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/44fd339d-b79a-4e52-a545-eac420475e67)

# Navigational Steps
## Step 1: Create a key pair
Click the left bar and click on All Services:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/28c6ffba-2c4e-4551-9766-e7efbf621f83)

Then under Compute select EC2

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/68d73da4-6026-495f-af90-2765e85c0dbf)

Then select key pairs

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/5b0c0790-579b-4056-839c-1006302b807d)

In the top right click on Create key pair

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/bfa82da6-8ada-4c87-a595-d680f1b0a01f)

Configure everything to look similar to this

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/3b62e8f9-8122-482a-b08b-edd9022543f4)

Then create the Key pair, Once this is created the keypair will download to your browser. I saved it to both Google drive and on my Desktop so I don't lose it:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/425466fa-c927-4bd8-b550-e10d63f18ad8)

## Step 2. Create a security group

Next go back to the dashboard and click on security groups:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/908caf73-3d70-46d2-a331-8b739057522a)

In the top right click on Create security group

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/a192dc8d-a189-4e41-b99d-e1862a1bd905)

Fill in the following for security groups

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/39a6f055-2049-4066-bf7f-899b355a0faa)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/b09115b7-c24a-44e2-b790-58ec9e21147d)

Then at the bottom click on create Security Group

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/eb783bfc-356d-4b02-9dca-dc0ef0df79e3)

## Step 3: Launch an instance

Go back to the EC2 Dashboard and Navigate to Launch instance

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/bd873e1a-e707-4197-a365-bc453b6492e6)

Once you have clicked on Launch an Instance, configure the following

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/c9dda058-4504-4041-b47f-1ddf58df756c)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/5585244d-d2de-4b92-8b98-6fe3c5c7833b)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/d2b2aac4-89b8-4411-aea5-80a5cbbcbe17)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/1af8d7cb-dec3-4157-b2d3-6d26989644ba)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/a3dc2f40-e97e-4291-bda4-81853295fca9)

Once the instance is launched, in the bottom right click view all instances

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/f289bb44-8139-45d1-a521-ca9268921b2c)

## Step 4: Connect to your instance from your SEC-440-LAN

Make sure you have your SSH key on your SEC-440-LAN computer and run the chmod command to give it the correct permissions.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/d2525a97-86ef-4efa-8384-559d1a58c281)

## Step 5: Set up Web Server on your Instance

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/7a803ced-8cf3-4f5f-ae65-4b6079083564)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/03a568b0-a01a-42d2-91db-723350720748)

After this is set you need to go into your security group and make the following changed then save

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/9f400f8e-edf6-49cc-bc00-f211bcf80c14)

## Step 6: Window Instance

First you need to create a new Security Group called Windows-Server

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/f72aff24-cf89-4c7d-9f6b-a4044e2a8b5c)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/30a86bd8-e2bd-40b8-bc32-40a1991f8b79)

Navigate back to instances and click on a new instance in the top right hand corner

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ca732abf-1c48-4d83-a7dc-787791aee95f)

After this is done, configure the new instance with the following

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/3865420a-017b-4bc4-9cc9-f1542911258f)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/a7bfadfd-66b6-4eeb-be22-8cc81538f60a)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/8ea389ad-21b5-4897-9f49-f6c3578a711c)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/f23f8147-e5a8-48b9-ad2b-fe7fa70c41aa)

After you have created the instance, to get the following Windows Generated password look below

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/79e8db4a-44dd-477a-8702-20363d3f5d76)

You will then need to decrypt the password 

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/40c69bfa-353d-4c81-84b7-d8578ffb8ff8)

After this is done install remmina on your Linux computer to be able to RDP.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/34272191-be88-45bb-99e2-c52ea2ba74aa)

Open up Remmina, and connect to the computer

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/1e3d4bfb-a97b-4d9d-a555-4578c3d650dc)

## Step 7: Clean up your instances

To terminate an instance look at the screenshot below

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/dea36de2-b8e4-435c-bae1-7e3e76f64c2b)
