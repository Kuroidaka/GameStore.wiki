## Authentication Functions

This module contains functions for user authentication in a web application. It includes functionality for signing up, logging in, and changing passwords. The code uses `bcryptjs` for password hashing, `jsonwebtoken` for generating JSON Web Tokens, and interacts with the database through the `DB` module.

### Dependencies

- `bcryptjs`: A library for hashing and comparing passwords.
- `jsonwebtoken`: A library for generating JSON Web Tokens.
- `DB`: The database module responsible for executing queries.

### Function Details

#### `signUp`

This function handles user registration. It expects a request object (`req`) and a response object (`res`). The function performs the following steps:

1. Extracts the username, email, and password from the request body.
2. Checks if the user already exists in the database.
3. Hashes the password using `bcrypt.hash()`.
4. Inserts the new user into the database.
5. Generates a JSON Web Token (`token`) for the new user.
6. Returns a 200 response with the token.

#### `login`

This function handles user login. It expects a request object (`req`) and a response object (`res`). The function performs the following steps:

1. Extracts the username and password from the request body.
2. Retrieves the user from the database based on the username.
3. Validates the user's password using `bcrypt.compare()`.
4. Generates a JSON Web Token (`token`) for the user.
5. Returns a 200 response with the token.

#### `changePassword`

This function handles changing the user's password. It expects a request object (`req`) and a response object (`res`). The function performs the following steps:

1. Extracts the current password and new password from the request body.
2. Retrieves the current password hash from the database.
3. Compares the current password with the stored hash using `bcrypt.compare()`.
4. Hashes the new password using `bcrypt.hash()`.
5. Updates the password in the database with the new hashed password.
6. Returns a 200 response with a success message.

### Export

The `auth` object containing the `signUp`, `login`, and `changePassword` functions is exported from the module using `module.exports`.

**Note:** Make sure to configure the `DB` module properly and ensure that the necessary database tables and environment variables are set up according to your application's requirements.
