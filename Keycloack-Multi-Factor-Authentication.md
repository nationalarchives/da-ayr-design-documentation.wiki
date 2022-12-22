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
