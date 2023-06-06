## Order Management Functions

This module contains functions for managing orders in a web application. The functions handle various operations such as creating a booking, accepting an order, and rejecting an order. The code is written in JavaScript and uses the `DB` module to interact with the database.

### Dependencies

- The `DB` module: This module is responsible for handling database connections, executing queries, and managing transactions. It is imported using `require('../config/database')`.

### Function Details

#### `booking`

This function handles the creation of a booking. It expects a request object (`req`) and a response object (`res`). The function performs the following steps:

1. Extracts the user ID, queue data, rent duration, and game list from the request body.
2. Defines an SQL query (`queryQueueOrder`) and parameter values (`valueQueueOrder`) for inserting data into the `QueueBookings` table.
3. Initializes a connection variable (`connection`) to store the database connection.
4. Tries to obtain a connection from the connection pool using `DB.getConnection()`.
5. Starts a transaction by invoking `connection.beginTransaction()`.
6. Executes the `queryQueueOrder` query using `connection.query()` and retrieves the `bookingID` from the inserted row.
7. Iterates over the game list and inserts game-specific data into the `BookingItems` table using individual queries.
8. Commits the transaction by calling `connection.commit()` if all queries succeed.
9. If an error occurs during any query execution, the function rolls back the transaction using `connection.rollback()`.
10. Releases the connection back to the pool using `connection.release()`.
11. Sends an appropriate response to the client indicating the success or failure of the booking operation.

#### `accept`

This function handles the acceptance of an order. It expects a request object (`req`) and a response object (`res`). The function performs the following steps:

1. Extracts the user ID and order ID from the request query.
2. Initializes a connection variable (`connection`) to store the database connection.
3. Tries to obtain a connection from the connection pool using `DB.getConnection()`.
4. Starts a transaction by invoking `connection.beginTransaction()`.
5. Updates the queue status to 'DONE' for the specified order ID using an SQL query (`queryUpdate`) and parameter values (`valueUpdate`).
6. Retrieves the order data from the `QueueBookings` table using an SQL query (`querySearchOrder`) and parameter values (`valueQuerySearchOrder`).
7. Calculates the rental end date based on the order's book date and rent duration.
8. Executes an SQL query (`totalPriceQuery`) to calculate the total price of the order by summing the product of `price` and `discount_value` from the `BookingItems` table.
9. Inserts the rental data into the `Rentals` table using an SQL query (`queryInsert`) and parameter values (`valueInsert`).
10. Commits the transaction by calling `connection.commit()` if all queries succeed.
11. If an error occurs during any query execution, the function rolls back the transaction using `connection.rollback()`.
12. Releases the connection back to the pool using `connection.release()`.
13. Sends an appropriate response to the client indicating the success or failure of the acceptance operation.

#### `reject`

This function handles the rejection of an order. It expects a request object (`req`) and a response object (`res`). The function performs the following steps:

1. Extracts the user ID and order ID from the request query.
2. Initializes a connection variable (`connection`) to store the database connection.
3. Tries to obtain a connection from the connection pool using `DB.getConnection()`.
4. Starts a transaction by invoking `connection.beginTransaction()`.
5. Updates the queue status to 'DECLINE' for the specified order ID using an SQL query (`queryUpdate`) and parameter values (`valueUpdate`).
6. Commits the transaction by calling `connection.commit()` if all queries succeed.
7. If an error occurs during any query execution, the function rolls back the transaction using `connection.rollback()`.
8. Releases the connection back to the pool using `connection.release()`.
9. Sends an appropriate response to the client indicating the success or failure of the rejection operation.

### Export

The `order` object containing the `booking`, `accept`, and `reject` functions is exported from the module using `module.exports`.

**Note:** Please make sure to configure the `DB` module properly and ensure that the necessary database tables and environment variables are set up according to your application's requirements.


# Order Management Module

The Order Management module provides functionality for managing orders, including retrieving order lists, getting order details, and editing orders.

## Functions

### `getListOrder(req, res)`

Retrieves a lCertainly! Here's the provided code converted into a GitHub Wiki page using GitHub-flavored Markdown syntax:

```markdown
# Order Management Module

The Order Management module provides functionality for managing orders, including retrieving order lists, getting order details, and editing orders.

## Functions

### `getListOrder(req, res)`

Retrieves a list of orders from the server.

Parameters:
- `req`: The request object.
- `res`: The response object.

### `getOrderDetail(req, res)`

Retrieves the details of a specific order from the server.

Parameters:
- `req`: The request object.
- `res`: The response object.

### `editOrder(req, res)`

Edits the details of a specific order on the server.

Parameters:
- `req`: The request object.
- `res`: The response object.

## Usage

To use the Order Management module in your project:

1. Import the necessary modules and dependencies:

   ```javascript
   const DB = require('../../config/database');
   const order = require('./order');
   ```

2. Use the module's functions as needed. Example usage:

   ```javascript
   // Get the list of orders
   order.getListOrder(req, res);

   // Get the details of an order
   order.getOrderDetail(req, res);

   // Edit an order
   order.editOrder(req, res);
   ```

## Contributing

Contributions to the Order Management module are welcome. If you encounter any issues or have suggestions for improvement, please submit a pull request or open an issue on the GitHub repository.

## License

This module is licensed under the [MIT License](https://opensource.org/licenses/MIT). Feel free to use and modify it according to your needs.
```

You can copy and paste this markdown code into your GitHub Wiki page, and it will be rendered as a formatted documentation page.