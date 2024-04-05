# Deliverables

Deliverable 1:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/bbd68877-ded1-4c98-be7e-5aa7ef19f709)

Deliverable 2:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/1e537e64-2c13-463f-99c7-eee281f0487b)

Deliverable 3:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/e2e18f51-cbca-41a7-a69d-ceb9c4330c15)

Deliverable 4:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/0743c876-77af-4f93-8974-e23712c62428)

Deliverable 5:

The redhat-release file, which holds details about the CentOS Linux distribution, was relocated to the /var/www/html directory through a copying process, resulting in the file's attributes being altered to align with those of the folder.


Deliverable 6a:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/b2fe3eeb-f6c7-44f5-ba70-b0055bd8856c)
* unconfined is the selinux type associated with the moved file

Deliverable 6b:

The redhat-release file, containing information about the CentOS Linux distribution, remains in its original context. However, if it is copied, the context will change.

Deliverable 7:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/a847383a-44fe-48e3-9315-dbee1f6e3065)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/a1eb5270-8a2d-4eac-bde0-601a8f180a64)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/3362d973-314a-46bf-a1e9-4c9bfd0cb43b)

Deliverable 8:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/1e55246d-b18b-428d-a710-36c0f91afaf3)

Deliverable 9:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/64bd9c36-028c-467f-9168-fe16c6c1d4c0)

Deliverable 10:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/a83d4559-1399-45f4-b227-0d29f46bbd5c)

Deliverable 11:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/0dce6bae-fba8-4f91-bcb0-e96e1bcb36b8)

Deliverable 12:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/d5ee5579-029b-46d1-b20a-a75da9bbea60)

# Steps

To start off, Navigate to your Web01 server and check to see that it can reach the internet. After you can see that your Web server can reach the internet, change the index.html file located at /var/www/html/ to include some data from this current lab.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/bb268393-30f3-44ae-bfc7-985b428c64dc)

After this was done I ran the following command

* sudo yum install policycoreutils policycoreutils-python-utils selinux-policy selinux-policy-targeted libselinux-utils setroubleshoot-server setools setools-console mcstrans

Once this ran through I created 4 new users using the commands below

* useradd regularuser
* useradd switcheduser
* useradd guestuser
* useradd restrictedduser

After this was done I ran through the lab and did deliverables up to 6. For deliverable 6 I ran the following commands shown in a screenshot to make a txt file with my username and hostname of the computer then used sudo to move it to the root location at var/www/html.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/042efe79-a887-4f6c-bb65-d74913e28b38)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/7e42c0be-4fd9-4b8d-b08a-8e792c81eb08)

Once this was done I did deliverable 6.


I then had to see if userdir was installed so I ran the following command

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/034077ea-23db-4aa8-add5-67f2d5253293)

After this was done I reconfigured the userdir.conf file

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/2781376f-5c48-48be-b95f-7a0c488b6fa7)

Once done, I ran the following commands to setup a public directory in the new users directory 

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/35fe77e3-c649-4e7d-9f39-5221eb076fd0)

Then, I ran the following commands to allow permissions to view this from my Xubuntu-LAN computer

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/7ab8df90-0773-405f-a96d-081a4dc4a340)

When this was finished my next task was to change the ssh port from 22 to 2222.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/6eba3ebc-58c1-42e5-a3f2-7873332d96cc)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/148fa9c7-604d-4b64-9ba4-4bb983d0b2b3)

I then went to disable su for regularuser

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/b1c053b9-74e0-447a-a6e2-968c622ddb3f)

