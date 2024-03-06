# Deliverables

Deliverable 1: 

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/9cd47206-ff01-410b-90ee-7215dcafdaf4)

Deliverable 2:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/11aa6528-45a7-4b74-8946-ba6eff2f2bb3)

Deliverable 3:

For the POST request for the github.com session I found that it had cached my login credentials and it shows me all the data it had to login to the github authentication app. I can see the Client_id, my username and password I used to login, authenticity_token, a return to portion and a timestamp_secret portion.

Deliverable 4:

I could not find the exact request while using Web Dev Tools in Firefox Network but I was able to find the request while in the Terminal

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/dbeacd6e-bdf2-446a-893e-f0f94fa64f40)

Deliverable 5:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/78fed757-891e-4fb5-bdcd-b793e5e892a6)

Deliverable 6:

https://github.com/Berrym-tech/SEC_440 

Deliverable 7:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/29e5ed1e-fa90-47af-8106-5d8cdba402be)

# Steps

## Step 1 Create an OAuth “test” app on Github

Navigate to Github Settings

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ef6612ea-d6aa-4a6f-97f5-36cebb3c089d)

From here go to Developer Settings

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/557fecaf-e9b4-4629-917a-2bf0ff4d63fe)

Click on Register a new OAuth application and fill in the following

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/865a9341-0610-4764-ab21-69c6b4900e37)

## Step 2 Configure a Flask webapp on xubuntu-wan that uses the Github OAuth “Test” app

Once Step 1 is complete, Copy the Github key to your Xubuntu-Lan 

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/edcc8c5d-6e70-43da-ab9a-231912994646)

Once this is done install python3 venv using the commands below

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/6fdf3e45-c942-4b5e-8f9c-e31de0ee0e80)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/8c6c0698-18a4-4cae-9299-ca7b19640c8f)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/e0ce7a34-d47f-423b-a171-066905e9fbf6)

After installing Python3 venv, create a new directory called oauthlab, navigate to the new directory and create a creds.json file shown below with the changes of potato being the client ID from your newly created auth test app and carrot being the key you just saved to github.key.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/6f55d74b-9e68-4ecb-9eb3-8aa8b553568a)

After the creds.json file was created, I made a new file called webapp.py and had it reference the json file I just created with the code shown below:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/37be1205-eb4d-4258-be45-6d4e59fe8274)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/1ca66a12-4baf-414d-af4b-3da41a7ba1fe)

Once the code was complete I created a virtual environment and I installed a few different services. I installed Wheel, Flask, pyOpenSSL and requests_oauthlib.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/8a37ef29-0dd5-4ce1-b734-01fffbeb83da)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/72c87bea-467b-4e59-a17b-254568797b3a)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/76406db6-0a5d-4491-98bd-99e35583feb4)

I then ran the script I just created and parsed to the webpage

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/5f21d46f-e182-4c40-8051-27309168d956)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/85d688c0-ff1f-4477-a5d7-7309eca953c4)


## Step 3 Monitor the OAuth process using Firefox Developer mode

Deliverables 1 - 6

## Step 4 Create an OAuth “prod” app on Github

For this step, Create a new Ubuntu 22.04 LTS instance and modify the EC2 Security group so that port 5000 is allowed through.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/17143f29-a39f-4091-996f-088b841f1450)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/670e9e7b-71a9-4104-80a1-1504c6f26b3f)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/3b9f063a-cf07-403d-b5dc-b7e72bd76600)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/02f7d62c-b89c-4735-b2ac-a225b4bd2257)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/0c974b34-08ff-47fe-852f-beb5743006bf)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/bf6d1d5a-7b06-42e5-b866-5c25be4cb4b1)

After the new instance has launched, repeat steps from step 1 to create a new github OAuth app called PROD on the EC2 server.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/c109f655-4f5e-4359-aa65-d4c277230af0)

## Step 5 Clone and update the Flask app to an AWS EC2 instance - and configure to use the OAuth “Prod” app

To do this I made a second webapp.py file on my AWS server called webapp2.py and did the following commands to set everything up.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/07c70ee8-770e-4335-b285-923558c9d8ce)

once this was done I ran the following commands from Step 2 on my new AWS instance to create the oauth request.

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/065a4ad0-d9be-4cce-a9fc-8084dfd27e5c)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/594bf4c7-fda6-4711-a0c8-7c3afdc41df6)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/ed6a0b76-91c5-4814-83f2-d3b486f48a36)
![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/26be66b3-9f11-4630-af39-726edf5840c0)

After I was done I navigated to my AWS public DNS address at port 5000 and saw this

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/e7c55e44-1927-45bc-a0dc-462c087b6ee1)

## Step 6 Reflection

The only part of this lab that I found hard was the last step. Step 5 was the only step that gave me some trouble because I screwed up when I created the new scripts to start the oauth and it caused my entire system to get screwed up. Once I fixed the mistake I was able to finish up the lab.