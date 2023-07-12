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

# `checkBannedUser` Middleware

The `checkBannedUser` middleware is a piece of code that allows you to verify if a user is banned before granting them access to certain routes or functionalities. This middleware utilizes the `isAdmin` and `isBanned` functions from the `service` module and interacts with a database using the `DB` object from the `../config/database` module.

## Usage

To use the `checkBannedUser` middleware, follow the example below:

```javascript
const DB = require('../config/database');
const service = require('../service');

const checkBannedUser = async (req, res, next) => {
  const { id: userID, username } = req.user;

  try {
    // Check if the user is an admin
    const { valid: validAdmin } = await service.isAdmin(username);

    if (validAdmin) {
      // User is an admin, allow access
      return next();
    }

    // Check if the user is banned
    const { banned } = await service.isBanned(userID);

    if (banned) {
      // User is banned, deny access
      return res.status(401).json({ msg: 'Account is banned' });
    }

    // User is not banned, proceed to the next middleware or route handler
    next();
  } catch (error) {
    console.log(error);
    return res.status(500).json({ msg: 'Server Error' });
  }
};

module.exports = checkBannedUser;
```

## Description

The `checkBannedUser` middleware is designed to run before a route handler or another middleware. It performs the following actions:

1. Destructures the `id` and `username` properties from the `req.user` object, which presumably contains information about the current user.

2. Tries to determine if the user is an admin by calling the `isAdmin` function from the `service` module, passing the `username` as a parameter. The `isAdmin` function queries the database to check if the username exists in the "Admins" table. If the username exists, it returns `{ valid: true }`, indicating that the user is an admin.

3. If the user is an admin (`validAdmin` is `true`), the middleware allows the request to proceed to the next middleware or route handler by calling `next()`.

4. If the user is not an admin, the middleware calls the `isBanned` function from the `service` module, passing the `userID` as a parameter. The `isBanned` function queries the database to check if the user is present in the "banned_users" table. If the user is banned, it returns `{ banned: true }`.

5. If the user is banned (`banned` is `true`), the middleware returns a response with status code 401 (Unauthorized) and a JSON object containing the message `'Account is banned'`.

6. If the user is neither an admin nor banned, the middleware allows the request to proceed to the next middleware or route handler by calling `next()`.

7. If any errors occur during the execution of the middleware (e.g., database errors), they are logged to the console, and a response with status code 500 (Internal Server Error) and a JSON object containing the message `'Server Error'` is returned.

## Integration

To use the `checkBannedUser` middleware in your application, you can incorporate it in your route handling process. Here's an example:

```javascript
const express = require('express');
const router = express.Router();
const checkBannedUser = require('../middlewares/checkBannedUser');

router.get('/protected-route', checkBannedUser, (req, res) => {
  // Handle the protected route logic here
});

module.exports = router;
```

In this example, the `checkBannedUser` middleware is applied to the `/protected-route` endpoint, ensuring that only non-banned users (except for admins) can access it. If the user is an admin, the request proceeds to the route handler. If the user is banned, a response with status code 401 and the message `'Account is banned'` is returned.

# `service` Module

The `service` module contains two asynchronous functions: `isAdmin` and `isBanned`. These functions interact with a database using the `DB` object from the `./config/database` module.

## Usage

To use the `service` module, follow the example below:

```javascript
const DB = require('./config/database');
const service = require('./service');
```

## Functions

### `isAdmin(username)`

The `isAdmin` function checks if a user with the given `username` is an administrator. It performs the following actions:

1. Executes a database query using the `DB.query` method to select all rows from the "Admins" table where the `username` matches the provided value.

2. Destructures the first row from the query result into the `checkAdmin` variable.

3. If `checkAdmin` contains at least one row (i.e., `checkAdmin.length >= 1`), it returns an object with the property `valid` set to `true`, indicating that the user is an admin.

4. If `checkAdmin` is empty, it returns an object with the property `valid` set to `false`, indicating that the user is not an admin.

### `isBanned(userID)`

The `isBanned` function checks if a user with the given `userID` is banned. It performs the following actions:

1. Executes a database query using the `DB.query` method to select all rows from the "banned_users" table where the `user_id` matches the provided value.

2. Destructures the first row from the query result into the `checkBan` variable.

3. If `checkBan` contains at least one row (i.e., `checkBan.length >= 1`), it returns an object with the property `banned` set to `true`, indicating that the user is banned.

4. If `checkBan` is empty, it returns an object with the property `banned` set to `false`, indicating that the user is not banned.

## Export

The `service` module exports an object containing the `isAdmin` and `isBanned` functions.

Example usage:

```javascript
const { isAdmin, isBanned } = require('./service');

// Use the functions as needed
const checkAdminStatus = async (username) => {
  const { valid } = await isAdmin(username);
  console.log(`User ${username} is admin: ${valid}`);
};

const checkBannedStatus = async (userID) => {
  const { banned } = await isBanned(userID);
  console.log(`User ${userID} is banned: ${banned}`);
};

checkAdminStatus('admin123');
checkBannedStatus(123);
```

In the example above, the `isAdmin` function is used to check if the user with the username 'admin123' is an admin, and the `isBanned` function is used to check if the user with the ID 123 is banned. The results are logged to the console.