Order Management Functions
This module contains functions for managing orders in a web application. The functions handle various operations such as creating a booking, accepting an order, and rejecting an order. The code is written in JavaScript and uses the DB module to interact with the database.

Dependencies
The DB module: This module is responsible for handling database connections, executing queries, and managing transactions. It is imported using require('../config/database').
Function Details
booking
This function handles the creation of a booking. It expects a request object (req) and a response object (res). The function performs the following steps:

Extracts the user ID, queue data, rent duration, and game list from the request body.
Defines an SQL query (queryQueueOrder) and parameter values (valueQueueOrder) for inserting data into the QueueBookings table.
Initializes a connection variable (connection) to store the database connection.
Tries to obtain a connection from the connection pool using DB.getConnection().
Starts a transaction by invoking connection.beginTransaction().
Executes the queryQueueOrder query using connection.query() and retrieves the bookingID from the inserted row.
Iterates over the game list and inserts game-specific data into the BookingItems table using individual queries.
Commits the transaction by calling connection.commit() if all queries succeed.
If an error occurs during any query execution, the function rolls back the transaction using connection.rollback().
Releases the connection back to the pool using connection.release().
Sends an appropriate response to the client indicating the success or failure of the booking operation.
accept
This function handles the acceptance of an order. It expects a request object (req) and a response object (res). The function performs the following steps:

Extracts the user ID and order ID from the request query.
Initializes a connection variable (connection) to store the database connection.
Tries to obtain a connection from the connection pool using DB.getConnection().
Starts a transaction by invoking connection.beginTransaction().
Updates the queue status to 'DONE' for the specified order ID using an SQL query (queryUpdate) and parameter values (valueUpdate).
Retrieves the order data from the QueueBookings table using an SQL query (querySearchOrder) and parameter values (valueQuerySearchOrder).
Calculates the rental end date based on the order's book date and rent duration.
Executes an SQL query (totalPriceQuery) to calculate the total price of the order by summing the product of price and discount_value from the BookingItems table.
Inserts the rental data into the Rentals table using an SQL query (queryInsert) and parameter values (valueInsert).
Commits the transaction by calling connection.commit() if all queries succeed.
If an error occurs during any query execution, the function rolls back the transaction using connection.rollback().
Releases the connection back to the pool using connection.release().
Sends an appropriate response to the client indicating the success or failure of the acceptance operation.
reject
This function handles the rejection of an order. It expects a request object (req) and a response object (res). The function performs the following steps:

Extracts the user ID and order ID from the request query.
Initializes a connection variable (connection) to store the database connection.
Tries to obtain a connection from the connection pool using DB.getConnection().
Starts a transaction by invoking connection.beginTransaction().
Updates the queue status to 'DECLINE' for the specified order ID using an SQL query (queryUpdate) and parameter values (valueUpdate).
Commits the transaction by calling connection.commit() if all queries succeed.
If an error occurs during any query execution, the function rolls back the transaction using connection.rollback().
Releases the connection back to the pool using connection.release().
Sends an appropriate response to the client indicating the success or failure of the rejection operation.
Export
The order object containing the booking, accept, and reject functions is exported from the module using module.exports.

Note: Please make sure to configure the DB module properly and ensure that the necessary database tables and environment variables are set up according to your application's requirements.