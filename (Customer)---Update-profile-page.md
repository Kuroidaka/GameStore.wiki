Sure! Here's the detailed description of the functions in the code you provided, formatted using GitHub Wiki syntax:

## Functions

### `getOne`

Fetches a user based on their ID, username, or email.

**Method:** `GET`  
**Route:** `/users/getOne`

**Parameters:**
- `id` (optional): The ID of the user.
- `username` (optional): The username of the user.
- `email` (optional): The email of the user.

**Request example:**
```
GET /users/getOne?id=123&username=johndoe&email=johndoe@example.com
```

**Response example (200 OK):**
```json
{
  "id": 123,
  "username": "johndoe",
  "display_name": "John Doe",
  "email": "johndoe@example.com",
  "phone": "1234567890",
  "address": "123 Main St",
  "total_points": 1000,
  "subscription_status": "active"
}
```

**Response example (404 Not Found):**
```json
{
  "msg": "User not found"
}
```

**Response example (500 Internal Server Error):**
```json
{
  "msg": "Error Server"
}
```

### `update`

Updates user information based on their ID.

**Method:** `PUT`  
**Route:** `/users/update`

**Parameters:**
- `id` (required): The ID of the user to update.

**Request example:**
```
PUT /users/update?id=123
```

**Request body:**
```json
{
  "username": "johndoe",
  "email": "johndoe@example.com",
  "phone": "1234567890",
  "address": "123 Main St"
}
```

**Response example (200 OK):**
```json
{
  "msg": "User updated successfully"
}
```

**Response example (404 Not Found):**
```json
{
  "msg": "User not found"
}
```

**Response example (500 Internal Server Error):**
```json
{
  "msg": "Server error"
}
```

These functions handle user retrieval and updating operations in the application. The `getOne` function fetches user information based on their ID, username, or email, while the `update` function updates user information based on their ID. Both functions interact with a database using the `DB` module.

Note: Replace the route `/users/getOne` and `/users/update` with the appropriate routes in your application. Adjust the method and route as per your application's requirements.