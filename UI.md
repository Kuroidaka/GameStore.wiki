# Two types of authentication 

**Admin**

Header: https://github.com/idaka123/GameStore/wiki/HEADER-LAYOUT
source: [Link](https://github.com/idaka123/GameStore-Admin)

Description: 
Dashboard: Upon logging in, the admin will be presented with a dashboard that provides an overview of the current state of the store, including the number of active rentals, revenue, and pending requests.

Game management: The admin should be able to add new games to the store's inventory, edit existing game details (such as availability, price, and description), and remove games that are no longer available.

User management: The admin should be able to create and manage user accounts, including updating user information, verifying user identities, and deactivating accounts as needed.

Rental management: The admin should be able to manage all active rentals, including approving rental requests, extending rental periods, and managing rental returns.

Payment management: The admin should be able to view and manage all payment transactions, including processing refunds and resolving payment issues.

Analytics and reporting: The admin should be able to generate reports and analyze data on the store's performance, including revenue, user activity, and popular game rentals.

Settings and configuration: The admin should be able to configure various settings and preferences, such as email notifications, password policies, and store policies.

**Customer**

source: [Link](https://github.com/idaka123/GameStore)


Feature: 

Authentication page: 
<img width="1196" alt="image" src="https://user-images.githubusercontent.com/75541791/236750756-999b874f-2a4d-47c3-a34a-141b017f979c.png">
having two main section
- Signin
- Signup

Description: having the validation for each input field, make sure user complete all of them, validation for the password and password confirmation, show error validate for user exited when registering, and error response when account do not exit or password incorrect when admin login


Game management : 
<img width="1460" alt="image" src="https://user-images.githubusercontent.com/75541791/236751241-407918df-ebd0-4ec2-b0ac-1546f9ae454a.png">

Description: getting the game data from DB, allow admin to manage on game from the database 
- Import, export new game
- Delete game 
- Edit game
-
_Still investigating_