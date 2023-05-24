booking Function
The booking function is an asynchronous function that handles the creation of a booking. It takes the user ID, queue data, rent duration, and game list from the request body.

The function begins by defining the SQL statement queryQueueOrder and the corresponding parameter values valueQueueOrder for inserting data into the QueueBookings table.
It establishes a connection by obtaining it from the connection pool using DB.getConnection().
It starts a transaction using connection.beginTransaction().
The function executes the query using connection.query(queryQueueOrder, valueQueueOrder) to insert the booking data into the QueueBookings table and retrieves the bookingID from the inserted row.
For each game in the gameList, it executes a separate query to insert the game-specific data into the BookingItems table.
After all the queries are executed successfully, the function commits the transaction using connection.commit().
If an error occurs during the execution of any query, the function rolls back the transaction using connection.rollback().
The connection is released back to the connection pool using connection.release().
Finally, the function sends an appropriate response to the client based on the success or failure of the booking process.
accept Function
The accept function is an asynchronous function that handles the acceptance of an order. It takes the user ID and order ID from the request query.

The function starts by defining the SQL statements for updating the queue status, searching for the order data, calculating the total price, and inserting the rental data into the Rentals table.
It establishes a connection by obtaining it from the connection pool using DB.getConnection().
It begins a transaction using connection.beginTransaction().
The function executes a query to update the queue status to 'DONE' using the provided orderId.
It executes a query to fetch the order data from the QueueBookings table based on the orderId.
The function calculates the rentalEndDate based on the book_date and rent_duration of the order.
It executes a query to calculate the totalPrice by summing the product of price and discount_value for the specific orderId.
The function inserts the rental data into the Rentals table using the calculated values and the user ID.
After all the queries are executed successfully, the function commits the transaction using connection.commit().
If an error occurs during the execution of any query, the function rolls back the transaction using connection.rollback().
The connection is released back to the connection pool using connection.release().
Finally, the function sends an appropriate response to the client based on the success or failure of the acceptance process.
reject Function
The reject function is an asynchronous function that handles the rejection of an order. It takes the user ID and order ID from the request query.

The function starts by defining the SQL statement for updating the queue status to 'DECLINE' based on the provided orderId.
It establishes a connection by obtaining it from the connection pool using DB.getConnection().
It begins a transaction using connection.beginTransaction().
The function executes a query to update the queue status to 'DECLINE' using the provided orderId.
After all the queries are executed successfully, the function commits the transaction using connection.commit().
If an error occurs during the execution of any query, the function rolls back the transaction using connection.rollback().
The connection is released back to the connection pool using connection.release().
Finally, the function sends an appropriate response to the client based on the success or failure of the rejection process.
The code utilizes the DB module to establish database connections, execute queries, and handle transactions. It ensures data consistency by using transactions and rollback mechanisms in case of errors during query execution.

Please note that the code assumes the existence of the necessary database tables and appropriate configurations for the DB module. Additionally, it is important to handle error responses appropriately based on your application's requirements.