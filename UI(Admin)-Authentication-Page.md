#  Login 
As an admin, I want to be able to input my account information on the login page, so that I can authenticate my identity and gain access to the admin page.

<img width="823" alt="image" src="https://user-images.githubusercontent.com/75541791/236761178-206c5d18-24f1-4398-a512-e472f95bbeb1.png">

> Allow user input account information for gaining access to the admin page



## Acceptance Criteria:

* The app having a function for automative redirect to auth page if the Token've still not stored on local storage
* When I navigate to the admin login page, I should see fields where I can input my username and password.
* On the password input field there is a eye icon to allow user reviewing the password've just input
* There should be a visible 'Login' button to submit my credentials.
* There should be a visible 'Register new account' button to slide into registering form
* If my credentials are incorrect, I should receive an error message.
* If my credentials are correct, I should be redirected to the admin page.

# Register
As a new admin, I want to be able to register a new account, so that I can gain access to the admin functionalities.


<img width="814" alt="image" src="https://user-images.githubusercontent.com/75541791/236761284-86c5ddc7-6d17-460b-81b0-9eb5b75d902b.png">

> Allow user to registering a new admin account

## Acceptance Criteria

* When I navigate to the admin registration page, I should see fields where I can input my chosen username, email, and password.
* The registration form should include a field to confirm my password to avoid typing mistakes.
* There should be a visible 'Next' button to submit my registration details, then the App will call the API '/signup' with the body data contains { username, email, password }
* When receive data from frontend through the API contain '/signup', 
* There should be a visible 'Already have an account' button to slide back to the login form.
* After successful registration, I should receive a confirmation email.
* If the registration is unsuccessful, I should receive an error message detailing what went wrong.

# Validation 
As an Admin , I want the authentication page to reliably validate the registration and login inputs,So that I can ensure that only authenticated and properly registered users can access the system.


## Acceptance Criteria 
* The system should not display the entered password in clear text. It should be masked or replaced by placeholder characters (such as asterisks or dots) to maintain security.

<img width="382" alt="image" src="https://user-images.githubusercontent.com/75541791/236761613-1562fbdf-36a1-4b9f-8415-60fe7e78b9b0.png">

<img width="349" alt="image" src="https://user-images.githubusercontent.com/75541791/236761644-70ca4ae0-4b92-4559-ad66-970e850ff286.png">

<img width="444" alt="image" src="https://user-images.githubusercontent.com/75541791/236761679-ae8853fa-22c5-4440-aac5-ccb77cfce2c7.png">

### For the registration page
* When I enter an email, username, password, and confirm password, the system should verify that all fields are filled in. If any field is left empty, the system should display an error message prompting me to fill in all required fields.

* When I enter an email in the email field, the system should validate that the email is in a correct format (i.e., [example@example.com](mailto:example@example.com)). If the format is incorrect, an error message should be displayed.

* When I enter a password and confirm password, the system should verify that the password and confirm password fields match. If they do not match, an error message should be displayed.

* When I enter a username, the system should check that the username is unique. If the username is already taken, an error message should be displayed.

<img width="402" alt="image" src="https://user-images.githubusercontent.com/75541791/236761706-ac08f202-e14b-435a-a672-cba84e6a0d95.png">

<img width="422" alt="image" src="https://user-images.githubusercontent.com/75541791/236761739-8dfa9f4e-f69b-49b0-9ea4-fedc02267f83.png">

### For the login page
* When I enter an email and password, the system should check that the email and password combination matches a registered user in the system. If there is no match, an error message should be displayed.

* When I enter an email and password and click on the "Login" button, I should be redirected to the dashboard if the email and password combination is correct. If the combination is incorrect, I should remain on the login page with an error message displayed.

* When I enter an incorrect password five times in a row, the system should lock the account and display a message informing me of the lock, as well as instructions on how to unlock the account.