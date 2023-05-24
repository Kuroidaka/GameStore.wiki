## Change Password

This function is responsible for changing the password of an admin user. It expects a request object (`req`) and a response object (`res`). The function performs the following steps:

1. Extracts the current password and the new password from the request body.
2. Retrieves the user ID from the authenticated user (`req.user.id`).
3. Executes a query to fetch the current password hash from the database for the specified user.
4. If the user is not found in the database, it returns a 404 error response.
5. Compares the provided current password with the stored password hash using `bcrypt.compare()`.
6. If the current password does not match the stored hash, it returns a 401 error response.
7. Hashes the new password using `bcrypt.hash()`.
8. Executes a query to update the password in the database with the new hashed password.
9. Returns a 200 success response with a message indicating that the password has been updated.
10. If any error occurs during the process, it returns a 500 error response indicating a server error.

### Request Body

The function expects the following properties in the request body:

- `currentPassword`: The current password of the admin user.
- `newPassword`: The new password to be set.

### Response

The function provides the following responses:

- Success (200): Returns a JSON response with a `message` property indicating that the password has been updated successfully.
- User Not Found (404): Returns a JSON response with an `error` property indicating that the user was not found in the database.
- Invalid Current Password (401): Returns a JSON response with an `error` property indicating that the provided current password is invalid.
- Server Error (500): Returns a JSON response with an `error` property indicating a server error occurred during the password change process.

**Note:** Make sure to configure the `DB` module properly and ensure that the necessary database tables and environment variables are set up according to your application's requirements.
