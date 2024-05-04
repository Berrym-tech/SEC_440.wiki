# Deliverables

# Steps
First step is to choose an Ubuntu based VM to use. I decided to use HA1 for this lab. The next step is to install the Tripwire package as shown as below

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/9a714a55-766f-42f3-aeac-a19fe8a558db)

Then run through the setup wizard as shown as below selecting everything highlighted

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/2cf1499d-0bf9-4ca9-99b3-9e813ce00cca)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/e6349a12-2090-415b-a3bd-a3754867e7e5)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/fe69adc0-de08-4a79-9a72-fa1b32d36d2d)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/3c715185-3b84-4d9c-ade7-d453b496d50c)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/9c80ae63-53b8-40a4-b060-a1a06329a202)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/b04427fe-dad9-443f-bf79-e91d042c9b47)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/dd1473d8-ad3e-4b1f-9ce6-863ebf82eb14)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/cffca657-fea8-41d9-8d13-4c0d214fe35c)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/a78917fc-5900-47e3-8c35-ae8322b5d79f)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/56740e33-2917-4e62-851c-eef376ee86fe)

Now that tripwire has been successfully installed we need to run through configuring the policies for it. To do this we first need to get into the tripwire directory located at /etc/tripwire/

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/81615e4b-dc8d-4f6b-bc76-432e74c4d2af)

From here we need to initialize the database for it using the command below and then enter the local passphrase

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/7fbf1e96-8901-4cb3-918c-4be5030de3d9)

When we run this we will see a bunch of errors saying there is no such file or directory. We then need to run a command to check and see if these don't really exist or if they are in the wrong location.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/b0662d21-7ca6-4c24-95a8-4d407ec209dc)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/99ab2d9d-8e70-4ed8-b3f4-ecb1472a291f)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/6b874645-f1da-4107-b208-b220547ec414)

To fix this we need to edit the config file for tripwire. Run a nano twpol.txt once in the tripwire directory

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/2dd3eef5-a4ab-4237-8bc1-18c621e6ac84)

Once in the directory make a few changes as shown as below

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/78c9b108-ab2d-4507-9aa6-74d94bb2d557)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/63d6ff0c-d16e-4d25-abe8-ab35bad003a0)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/1721279d-c339-4562-8bcc-169616033de4)


