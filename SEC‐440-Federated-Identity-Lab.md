# Deliverables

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


## Step 3 Monitor the OAuth process using Firefox Developer mode

## Step 4 Create an OAuth “prod” app on Github

## Step 5 Clone and update the Flask app to an AWS EC2 instance - and configure to use the OAuth “Prod” app

## Step 6 Reflection

