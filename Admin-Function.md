
# [Discount] (https://github.com/idaka123/GameStore/wiki/(Admin)-Discount-Code)

# [Ban Feature](https://github.com/idaka123/GameStore/wiki/Ban-Feature)

# [Authenticate](https://github.com/idaka123/GameStore/wiki/(Admin)-Authentication-Page)

### User Interface:
   * Design a login form where admin users can enter their credentials (username and password).
   * Include a "Login" button for submitting the form.
   * Design a registration form for new admin users to create an account, including fields such as username, password, password confirm and email.
   * Include a "Register" button for submitting the registration form.
   * Include a "Already account, sign up now" button for admin had an account before

### User Registration:
   * Create a database table or collection to store admin user data, including username, hashed password, and email.
   * Implement a frontend function to validate the empty input field, email format,...
   * Implement a backend function to validate and store the registration data securely in the admin user database.
   * Use appropriate security measures, such as hashing and salting, to store passwords securely.

### Login Validation:
   * On the server-side, validate the submitted login credentials( account existing, password incorrect).
   * Check if the entered username and password match the records in the admin user database.
   * Use appropriate security measures, such as comparing hashed passwords, to ensure secure validation.

### Session Management:
   * Generate a authentication token upon successful login.
   * Store the or token securely on the local storage or in a secure cookie.
   * Associate the session with the admin user to maintain their authenticated state.

### Protected Admin Pages:
   * Implement a middleware or authorization function that checks if the admin user is authenticated before granting access to protected admin pages.
   * Restrict access to admin functionality and pages to only authenticated admin users.

### Error Handling:
   * Handle authentication errors appropriately by displaying relevant error messages if the login credentials are invalid or registration data is incorrect or incomplete.


### Password Reset Functionality (Optional):
   * Implement a "Forgot Password" feature to allow admin users to reset their passwords if they forget them.
   * Provide a mechanism for admin users to enter their registered email address to receive a password reset link or code.
   * Validate the email address and generate a secure password reset token or code.
   * Send an email to the admin user with instructions and a link to the password reset page.
   * Implement the password reset page, where admin users can enter a new password and update their credentials.

# Revenue Management:
### View revenue statistics and charts:

* Collect and store transaction data with timestamps.
* Analyze the data and calculate revenue based on different time intervals (daily, monthly, yearly).
* Use charting libraries or tools to create visual representations of the revenue data.

### Provide revenue metrics and filters for analysis:

* Define various revenue metrics such as total revenue, revenue by game, revenue by genre.
* Implement filtering options to allow admins to filter revenue data based on specific criteria.

### Generate reports or export revenue data:

* Create a reporting module that generates revenue reports in different formats (PDF, CSV, etc.).
* Provide options for admins to export revenue data in a downloadable format.

# [Game Management:](https://github.com/idaka123/GameStore/wiki/(ADMIN)-Game-management-page)

### Modify game status, quantity, name, and details:

* Build an admin interface to manage game information and settings.
* Allow admins to update game status (available/unavailable), quantity, name, and other details through the interface.

### Search for games and apply sorting options:

* Implement a search functionality that allows admins to search games by name.
* Provide sorting options (genres, price, date added) to allow admins to sort the game list.

### Update game tags and genres:

* Enable admins to modify game tags and genres through the admin interface.
* Update the database or data storage to reflect the changes.

### View reviews and update comment status:

* Implement a review management system that associates reviews with specific games.
* Allow admins to view reviews for a specific game and update the status of each comment (public, rejected, pending).

# [Admin Account Management](https://github.com/idaka123/GameStore/wiki/UI(Admin)-Admin-Account-Management):

### Create new admin accounts:

* Develop a registration functionality specifically for admin accounts.
* Store admin account information securely in a database or user management system.

### Provide account management options:

* Build an admin profile page where admins can modify their account information (name, username, password).
* Implement validation and security measures, such as password hashing and strength requirements.

### Update password for admin account
* Function to change the password of an admin user. 
* Retrieves the current password hash
* compares it with the provided current password
* Updates the password in the database with the new hashed password.
* Returns success or error responses based on the outcome.


# [Order Bookings](https://github.com/idaka123/GameStore/wiki/(ADMIN)-Order-Page)

* Design an admin booking form that allows admins to create new order bookings for renting games.
* Adjusting the order status or information such as `start-date`, `end-date`, `address`, `phone number`, status contain the list below `[waiting, done, decline]`
* Implement validation checks and availability verification before confirming the booking.

# Customer Account Management:

### Create new customer accounts:

* Develop a registration functionality for customer accounts.
* Store customer account information securely in a database or user management system.

### Modify user account information:

* Build a user profile page where customers can view and update their account information.
* Implement validation and security measures for account updates.

### Add discounts or special offers to customer accounts:

* Implement a discount management system that allows admins to apply discounts or special offers to customer accounts.
* Update customer account data to reflect the applied discounts.

### Update customer account status:

* Develop a system to track and manage customer account statuses, such as member levels.
* Implement functionality that allows admins to upgrade customer accounts to higher member levels.

### Ban customer accounts:

* Build an admin interface to manage customer accounts and access control.
* Implement functionality that allows admins to ban customer accounts, restricting their access to rental and customer service features.

# Notification Management:

### Send system-wide announcements or notifications:

* Develop a notification system that allows admins to compose and send announcements to customers or other admins.
* Implement a notification interface where admins can select the target audience and compose the message.

### Enable email notifications to customers:

* Integrate with an email service provider to send email notifications to customers.
* Develop templates for email notifications and include dynamic content.
* Customize target audience


# [File Management](https://github.com/idaka123/GameStore/wiki/File-management)

Utilize for image file path storage on database, and stream image




