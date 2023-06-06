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

Certainly! Here's a detailed description of each function in the provided code:

1. `getListOrder(req, res)`: This function retrieves a list of orders from the server.

   - It first establishes a database connection using `DB.getConnection()`.
   - It defines a SQL query to select the necessary order information from the `QueueBookings` table, joining it with the `Admins` and `Users` tables.
   - It executes the query using `connection.query()` and stores the result in `orderInfo`.
   - If `orderInfo` is not empty, it sends a success response with the order information as a JSON object. Otherwise, it sends a 404 error response indicating that no orders were found.
   - If an error occurs during the process, it sends a 500 error response indicating a server error.

2. `getOrderDetail(req, res)`: This function retrieves the details of a specific order from the server.

   - It extracts the `orderId` from the query parameters using `req.query.orderId`.
   - It establishes a database connection using `DB.getConnection()`.
   - It defines a SQL query to select the necessary order details from the `QueueBookings`, `BookingItems`, `Games`, `Admins`, and `Users` tables, joining them based on the foreign key relationships.
   - It executes the query using `connection.query()` and stores the result in `orderDetail`.
   - If `orderDetail` is not empty, it sends a success response with the order details as a JSON object. Otherwise, it sends a 404 error response indicating that the order was not found.
   - If an error occurs during the process, it sends a 500 error response indicating a server error.

3. `editOrder(req, res)`: This function edits the details of a specific order on the server.

   - It extracts the `orderId` from the query parameters using `req.query.orderId`.
   - It retrieves the updated order details from the request body as a JSON object using `req.body`.
   - It establishes a database connection using `DB.getConnection()`.
   - It begins a transaction using `connection.beginTransaction()` to ensure data consistency.
   - It generates an SQL update query dynamically by iterating over the keys of the `json` object and constructing the SET clause for the query.
   - It executes the update query using `connection.query()`.
   - It commits the transaction using `connection.commit()`.
   - Depending on the value of `queue_status` in the query parameters, it calls the `accept()` or `reject()` function from the `order` module to perform further actions.
   - Finally, it sends a success response with a JSON message indicating that the order has been successfully updated.
   - If an error occurs during the process, it rolls back the transaction using `connection.rollback()`, and if an error occurs during the rollback, it sends a 500 error response indicating a server error.

These functions provide the necessary functionality to manage orders, including retrieving order lists, getting order details, and editing orders.