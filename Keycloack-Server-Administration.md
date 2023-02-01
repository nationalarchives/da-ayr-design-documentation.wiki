# Creating a new realm

To create a new realm, click on the dropdown menu on the left and press "Create Realm" button

<img width="289" alt="Screenshot 2023-02-01 at 10 25 46" src="https://user-images.githubusercontent.com/38782977/216017954-afa970cc-c9b7-4729-85df-1f5e7cbdf479.png">


Give it a name, ensure enabled is set to on, then press "Create" button


<img width="1214" alt="Screenshot 2023-02-01 at 10 29 10" src="https://user-images.githubusercontent.com/38782977/216018678-cf532bf0-4bdf-4440-b318-6bcf68ab74ea.png">

# Creating a new client application

To create a new client application, press "Client" on the left hand side menu, then press "Create client" button.

<img width="1236" alt="Screenshot 2023-02-01 at 10 33 38" src="https://user-images.githubusercontent.com/38782977/216019373-25f33130-4a91-4694-8c42-fe25e271e336.png">

On the next page, select client type `OpenID Connect`, name it and press "Next" button.

Once in the client details page, in `Access settings`, fill in the following fields with the URL the app is running on, followed by a star, as in the picture

<img width="843" alt="Screenshot 2023-02-01 at 10 39 12" src="https://user-images.githubusercontent.com/38782977/216020716-cf891414-b474-4c32-9f02-18b4bd01a20d.png">

The most important one is `Valid redirect URIs`. This is the URL the client app will initiate the request from.

In the "Credentials" tab, copy the client secret and store it in the client app secret repository.

# Creating new users

Left side menu "Users", then "Add user"
<img width="1225" alt="Screenshot 2023-02-01 at 10 47 32" src="https://user-images.githubusercontent.com/38782977/216022611-38473a0f-18a5-4227-8676-3f828d29f3cc.png">

In "Create user" page, fill in Username and Email fields. These are mandatory fields. Please note that Keycloack only flags Username as mandatory but Django needs both Username and Email. First name and last name are not mandatory and not necessary for development purposes. In production these should also be mandatory.
<img width="1232" alt="Screenshot 2023-02-01 at 10 51 57" src="https://user-images.githubusercontent.com/38782977/216023322-ce052a95-832f-4dd4-ab23-0b0839487439.png">

In "Credentials" tab, press "Set password" and enter a password. For development purposes Temporary toggle should be switched to off. In production it should be on.



