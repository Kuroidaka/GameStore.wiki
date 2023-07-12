## Ban User Feature

The ban user feature allows administrators to ban a user account, preventing them from accessing certain functionalities or resources within the system.

### Endpoint

Ban(POST): http://localhost:8000/customer/ban?id=1


#### Request Parameters

- `id:adminID` (required): The ID of the admin who is performing the ban action.
- `userID` (required): The ID of the user to be banned.

#### Request Body

- `reason` (required): The reason for banning the user.

#### Response

- 200 OK: The user was successfully banned.
- 404 Not Found: The user or admin was not found.
- 500 Server Error: An error occurred on the server.

### Unban User Feature

The unban user feature allows administrators to lift a ban on a previously banned user account, restoring their access to the system.

### Endpoint

UnBan(POST): http://localhost:8000/customer/un-ban?id=1 



#### Request Parameters

- `id:adminID` (required): The ID of the admin who is performing the unban action.
- `userID` (required): The ID of the user to be unbanned.

#### Response

- 200 OK: The user was successfully unbanned.
- 404 Not Found: The user is not currently banned.
- 500 Server Error: An error occurred on the server.

