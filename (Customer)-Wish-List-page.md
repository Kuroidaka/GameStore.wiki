## Workflow Description

This code represents a workflow for managing a user's wishlist for games. The workflow includes adding games to the wishlist and removing games from the wishlist. The code utilizes a database connection to perform the necessary operations.

### Adding a Game to the Wishlist

To add a game to the wishlist, the following steps are performed:

1. Retrieve the `gameId` from the request body.
2. Retrieve the `id` of the user from the `req.user` object.
3. Get a database connection from the pool.
4. Begin a database transaction.
5. Check if the user already has a wishlist by querying the `wishlists` table with the `customer_id`.
6. If the wishlist doesn't exist:
   - Insert a new record into the `wishlists` table with the `customer_id`.
   - Retrieve the `wishListId` from the inserted row.
   - Insert a new record into the `wishItems` table with the `wishListId` and `gameId`.
7. If the wishlist exists:
   - Retrieve the `wishListId` from the first row of the `wishListExists` result.
   - Check if the game already exists in the wishlist by querying the `wishItems` table with the `wishlist_id` and `gameId`.
   - If the game doesn't exist:
     - Insert a new record into the `wishItems` table with the `wishListId` and `gameId`.
   - If the game already exists, return a response with a status of 400 and a JSON object containing the message "Game already exists in wishlist."
8. Commit the transaction.
9. Return a response with a status of 200 and a JSON object containing the message "Game added to wishlist."

### Removing a Game from the Wishlist

To remove a game from the wishlist, the following steps are performed:

1. Retrieve the `gameId` from the request body.
2. Retrieve the `id` of the user from the `req.user` object.
3. Get a database connection from the pool.
4. Begin a database transaction.
5. Check if the wishlist exists for the user by querying the `wishlists` table with the `customer_id`.
6. If the wishlist doesn't exist, return a response with a status of 400 and a JSON object containing the message "Wishlist does not exist."
7. If the wishlist exists:
   - Retrieve the `wishItemId` from the first row of the `wishlistExists` result.
   - Check if the game exists in the wishlist by querying the `wishItems` table with the `wishlist_id` and `gameId`.
   - If the game exists:
     - Delete the record from the `wishItems` table with the `wishlist_id` and `gameId`.
   - If the game doesn't exist, return a response with a status of 400 and a JSON object containing the message "Game does not exist in wishlist."
8. Commit the transaction.
9. Return a response with a status of 200 and a JSON object containing the message "Game removed from wishlist."

Note: The code also includes error handling for database errors. If an error occurs during the transaction, the code rolls back the transaction and returns a response with a status of 500 and a JSON object containing the message "Server Error." Finally, the code releases the database connection back to the pool.

This workflow can be integrated into an application to provide wishlist functionality for users.