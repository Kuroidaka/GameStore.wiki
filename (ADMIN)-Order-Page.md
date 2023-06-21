### Order management page:
![image](https://github.com/idaka123/GameStore/assets/75541791/3ec21c6b-67c0-400b-bdfb-e7ca3ee1ffd3)

# Order Management Table

The `Table` component is a crucial part of the Order Management function in our application. It is responsible for displaying and organizing order data in a tabular format. This document provides an overview of the main purpose and usage instructions for the `Table` component.

## Purpose

The main purpose of the `Table` component is to present order data in a visually appealing and interactive manner. It enables users to view, sort, and interact with order information efficiently. Here's a breakdown of its main functionalities:

- Displaying Order Data: The `Table` component retrieves order data from the `OrderContext` and renders it in a tabular format. Each column represents a specific attribute of an order, such as the order ID, customer name, start time, end time, distribution details, status, discount, price, and options.

- Sorting and Pagination: Users can sort the table by clicking on column headers. Additionally, the `Table` component supports pagination, allowing users to navigate through multiple pages of order data.

- Order Detail Modal: Clicking the "UPDATE" button in the "OPTION" column triggers a modal that displays detailed information about the selected order. This feature provides users with the ability to view and modify specific order details.

## Usage

To integrate the `Table` component into your development process, follow these steps:

1. Set up the `OrderContext`: Ensure that the `OrderContext` is properly implemented to provide the order data required by the `Table` component.

2. Define Column Configuration: Customize the `columns` array to match the desired order attributes to display. Each column object should include properties such as `name`, `selector`, `sortable`, `header`, `cell`, and `sortFunction` (if needed). You can modify the existing columns or add new ones based on your specific requirements.

3. Handle Modal Interaction: Implement the `modalFeature` object, which includes `open` and `close` methods. These methods manage the visibility of the order detail modal and should be connected to appropriate UI elements within the `Table` component.

4. Render the `Table` Component: Place the `Table` component within your application, ensuring that the `value` prop is connected to the `orders` array from the `OrderContext`. Customize additional props such as `paginator`, `rows`, `scrollHeight`, and `tableStyle` as needed.

## Example

Below is an example usage of the `Table` component within a React application:

```jsx
import React from 'react';
import OrderContext from '~/Context/Order.context';
import Table from '~/path/to/Table';

const OrderPage = () => {
  // Provide order data through the OrderContext
  const orders = [
    // ...order data objects
  ];

  return (
    <OrderContext.Provider value={{ orders }}>
      <Table />
    </OrderContext.Provider>
  );
};


```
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



### References

- [Node.js Documentation](https://nodejs.org/docs/)
- [MySQL Documentation](https://dev.mysql.com/doc/)

Feel free to add any additional references or resources that are relevant to the Order Management System.

That's it! You now have an overview of the Order Management System module and how to use its methods.