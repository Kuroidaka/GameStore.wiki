![image](https://github.com/idaka123/GameStore/assets/75541791/3ec21c6b-67c0-400b-bdfb-e7ca3ee1ffd3)
![image](https://github.com/idaka123/GameStore/assets/75541791/fe023695-b45b-4ef2-9271-8a156c64bad7)
![image](https://github.com/idaka123/GameStore/assets/75541791/b964d38b-f1dd-49ee-b279-2e4ca13b369b)

Backend:
## Order Management System

The Order Management System is a JavaScript module that provides functionality for handling order bookings and management. It includes methods for booking orders, accepting and rejecting orders, retrieving order lists and details, editing orders, and retrieving orders associated with specific game IDs.

### Installation

To use the Order Management System module, follow these steps:

1. Ensure you have Node.js installed on your system.
2. Clone the repository to your local machine.
3. Install the dependencies by running the command: `npm install`.
4. Include the module in your project using the following code: 
   ```javascript
   const order = require('<path-to-order-module>');
   ```

### Methods

#### `booking(req, res)`

This method handles the booking of orders. It expects a request (`req`) and response (`res`) object as parameters. The method retrieves necessary data from the request body, performs SQL queries to insert the order details into the database, calculates the final price, and commits the transaction if successful. It returns a JSON response indicating the success or failure of the booking.

Example usage:
```javascript
order.booking(req, res);
```

#### `accept(req, res)`

This method handles accepting an order. It expects a request (`req`) and response (`res`) object as parameters. The method retrieves the user ID and order ID from the request, updates the order status and rental dates in the database, and commits the transaction. Currently, the response is commented out, so it doesn't return any response to the client.

Example usage:
```javascript
order.accept(req, res);
```

#### `reject(req, res)`

This method handles rejecting an order. It expects a request (`req`) and response (`res`) object as parameters. The method retrieves the user ID and order ID from the request, updates the order status in the database, and commits the transaction. Currently, the response is commented out, so it doesn't return any response to the client.

Example usage:
```javascript
order.reject(req, res);
```

#### `getListOrder(req, res)`

This method retrieves a list of orders from the database. It doesn't require any parameters. The method performs an SQL query to fetch the order information and returns a JSON response with the order data.

Example usage:
```javascript
order.getListOrder(req, res);
```

#### `getOrderDetail(req, res)`

This method retrieves detailed information about a specific order. It expects an order ID to be provided in the request query. The method performs an SQL query to fetch the order details, including the associated game, customer, and other relevant information. It returns a JSON response with the order detail data.

Example usage:
```javascript
order.getOrderDetail(req, res);
```

#### `editOrder(req, res)`

This method handles editing an order. It expects a request (`req`) and response (`res`) object as parameters. The method retrieves the updated order information from the request body and updates the corresponding order record in the database. It also handles updating the customer's phone number if provided. The method checks the `queue_status` query parameter and calls either the `accept` or `reject` method accordingly. It returns a JSON response indicating the success or failure of the order update.

Example usage:
```javascript
order.editOrder(req, res);
```

#### `getOrderByGameId(req, res)`

This method retrieves orders associated with a specific game ID. It expects a game ID to be provided in the request query. The method performs an SQL query to fetch the order information related to the given game ID and returns a JSON response with the order data.

Example usage:
```javascript
order.getOrderByGameId(req, res);
```

### Contributing

Contributions to

 the Order Management System module are welcome! If you find any issues or want to add new features, please open an issue or submit a pull request.

### License

The Order Management System module is released under the [MIT License](https://opensource.org/licenses/MIT).

### Acknowledgements

The Order Management System module is developed using JavaScript and utilizes the functionality provided by the `DB` module for database operations.

### Authors

- [Your Name](https://github.com/your-username)

Please make sure to update the author list if you make any contributions.

### References

- [Node.js Documentation](https://nodejs.org/docs/)
- [MySQL Documentation](https://dev.mysql.com/doc/)

Feel free to add any additional references or resources that are relevant to the Order Management System.

That's it! You now have an overview of the Order Management System module and how to use its methods.