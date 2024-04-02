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

