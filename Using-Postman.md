This Wiki explains how to connect the Stripe sample APIs into Postman to demonstrate how this works with other developments so that documentation can be written and tested.

# Setting up Postman to test and write API documents
## Introduction
The Stripe API is organised around REST.  It does not support bulk updates and a you can only work on one object per request.
### Prerequisites
You will need to create a Stripe Account

### Connecting to Postman
* Set up a Postman account if you do not already have one
* In the search bar at the top of the screen, type ***Stripe Developers***
* Select to show the Stripe Developers page
* Right click over the Stripe API top level folder and select ***Fork***
* Type a name that reflects the fork you are creating
* Select a Workspace to store your Stripe API collection or leave as the default My Workspace.
* Select ***Fork Collection*.**

### Obtaining the Stripe API Key
* Logon to Stripe
* In the search bar type ***api keys***
* In the results select **Developers > API Keys**
* Look for the heading Secret Key
* Select ***Reveal Secret Key***
* Copy the secret key

### Entering the secret key into Postman
* In Postman, on the side bar, select Environment
* Select New Environment and rename to reflect the API you are going to be working on
* Select under variable and type ***secret_key***
* In the variable field, paste the secret key.
* On the right hand side of the page, click on the drop down arrrow
* change the environment to select the new environment

### Associate the secret key to the Stripe API
* Select Collections from the sidebar
* Right click over the forked Stripe API collection
* The right-hand of the page will change to should the authorisation screen
* Change the drop down option to Bearer Token
* In the blank box alongside Token type {{ and select secret key from the list.

## How to Connect to the Stripe API
To access Stripe API's you need to access `https://api.stripe.com`