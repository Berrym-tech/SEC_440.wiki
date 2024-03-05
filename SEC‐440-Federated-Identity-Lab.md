# Deliverables

Deliverable 1: 

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/9cd47206-ff01-410b-90ee-7215dcafdaf4)

Deliverable 2:

![image](https://github.com/Berrym-tech/SEC_440/assets/71224774/11aa6528-45a7-4b74-8946-ba6eff2f2bb3)

Deliverable 3:

For the POST request for the github.com session I found that it had cached my login credentials and it shows me all the data it had to login to the github authentication app. I can see the Client_id, my username and password I used to login, authenticity_token, a return to portion and a timestamp_secret portion.

Deliverable 4:


Deliverable 5:


Deliverable 6:


Deliverable 7:


Deliverable 8:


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

## Step 4 Create an OAuth “prod” app on Github

## Step 5 Clone and update the Flask app to an AWS EC2 instance - and configure to use the OAuth “Prod” app

## Step 6 Reflection

