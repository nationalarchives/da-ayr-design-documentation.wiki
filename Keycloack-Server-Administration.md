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

In "Credentials" tab, press "Set password" and enter a password. For development purposes "Temporary" toggle should be switched off. In production it should be on.

# Creating new roles

Left side menu "Realm Roles", "Create role".

<img width="1244" alt="Screenshot 2023-02-01 at 11 02 14" src="https://user-images.githubusercontent.com/38782977/216025415-a11fc9d9-a6b5-48f6-9425-fb671aaa620e.png">


# Creating new groups

Left side menu "Groups", "Create group".
<img width="1247" alt="Screenshot 2023-02-01 at 11 00 16" src="https://user-images.githubusercontent.com/38782977/216025073-f19a25dd-75d4-41c0-b7aa-bb27de9b41a0.png">

### Assign roles to groups

In "Role Mapping" tab, press "Assign role" and select the desired role.
<img width="1238" alt="Screenshot 2023-02-01 at 11 03 32" src="https://user-images.githubusercontent.com/38782977/216025752-ae476d32-9318-404e-8dd3-f92154a8b18d.png">

### Assign user to groups

In "Members" tab, press "Add member" and select the desired user.

<img width="983" alt="Screenshot 2023-02-01 at 11 05 04" src="https://user-images.githubusercontent.com/38782977/216026115-c287f4b0-d966-45dc-8f32-a065fcb730d1.png">

# Creating a new resource

Client, "Authorization" tab

# Multi Factor Authentication

### Enforce new users to configure one time password (OTP)

Go to `Authentication/ Required Actions`.

Activate  `Enabled` and `Set as default action` for `Configure OTP` required action.


<img width="1792" alt="Screenshot 2022-12-22 at 15 15 05" src="https://user-images.githubusercontent.com/38782977/209165123-0f163766-b081-4f2e-bbd0-ce6fd6443856.png">

Create a new user and add `Configure OTP` in Required user action.

<img width="1791" alt="Screenshot 2022-12-22 at 15 19 57" src="https://user-images.githubusercontent.com/38782977/209166016-b045ca31-14cc-4c08-b6be-4c0b9f5fb07f.png">

Login as the newly created user. The first time you will be prompted to activate mobile Authenticator and to change your password.


<img width="557" alt="Screenshot 2022-12-22 at 14 31 22" src="https://user-images.githubusercontent.com/38782977/209166457-e4d36d48-7703-474e-b819-a55f5f92c2bb.png">

Enter the one time code and change your password.

At each login attempt, the user will be asked to enter the authenticator code.


<img width="591" alt="Screenshot 2022-12-22 at 15 24 23" src="https://user-images.githubusercontent.com/38782977/209167092-51d13046-c417-4169-87fc-7b0930164122.png">
