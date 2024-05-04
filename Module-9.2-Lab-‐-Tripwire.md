# Deliverables

Deliverable 1: 

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/f56585b8-3dae-44a1-ab27-1e86a510adce)

Deliverable 2:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/063d535a-a9b4-428f-9f96-a05884e35f8b)

Deliverable 3:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/1a40ad06-e8d4-4eb0-9de5-0418d807f115)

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
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/a43e7e1b-80a5-4825-b0d2-8662c9b82b97)

Once the file has been edited and saved, run the command shown below

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/30e67ae1-acc6-4708-bd2e-7a92de278378)

Then, re-run the tripwire --init command to reinitialize the database and then run a tripwire --check command to see if any errors pop up.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/11949d0b-2a97-460d-be5d-3f7aa7bcefef)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/87413e59-3efa-4e56-ab59-293555a5bfb7)

When this finishes, make a new file on the root directory and run the tripwire --check command again

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/d12757c9-126d-470c-b1f2-5c6702ee5586)

2 Violations should show up

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/63fa5dfe-c034-452c-81c1-bccd71a3f8d6)

From here install apache2 and then go to edit the twpol.txt file and make the changes shown below (Add to Bottom of File)

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/83b9e19f-4e55-4c02-be95-dbcd3c1c500a)

When this change has been made run the commands shown below

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/9f407a67-14ac-44e7-b747-3580d5d61049)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/6c8fe5ae-fc3c-481f-b00d-03490d2bbb20)

Once this has been complete we need to add a new rule to help email tripwire changes.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/fd2c82d8-1036-48b2-b45f-d65bf9bbc6d9)

Once changed rerun the check init command and twadmin commands shown below

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/b3e4b019-f4a8-4e05-b7ce-df7d0b4dfe14)

Once run then run a new command shown below

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/054f576f-ddaf-4e0b-8e47-753773b8b573)

This might not work so we are going to move on. The next move is to setup Cron for scheduled checking. To do this we need to edit the crontab file by running the following command and then we need to edit the file adding what is shown below

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/d2bd22f8-1172-486e-a8e3-2d18624179b1)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/c38a350e-dcf7-4acb-84c9-4a068008b333)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/f1c30e4a-01e9-4a78-9458-43f5ce8c81a3)

Once Cron has been restarted we need to run the following command to read the report.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/681593ec-43bc-4ae1-9b34-541d448b1dc4)






