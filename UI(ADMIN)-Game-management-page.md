# As an administrator of the game store web app, I want to update the game management page UI, so that I can efficiently manage the game products.

## Task 1: Update the header section
As an administrator,
I want to see a title "Game product" and two buttons for importing and exporting games
So that I can easily identify and perform import/export operations.
![Screenshot_118](https://github.com/idaka123/GameStore/assets/91709267/f8e66840-7ceb-4a3f-81ad-adfa3a33c836)
### Acceptance Criteria
* The header section should display the title "Game product".
* Two buttons for importing and exporting games should be visible.
## Task 2: Update the search bar
As an administrator,
I want an improved search bar functionality, using url 'game?gamename' with data 
> { gameName }
 - From server will use the query 
> SELECT TOP 1 * FROM Game WHERE gameName = @gameName

 - If having data response status(200) and data {game}
 - Else response status(404) and { msg: 'game not found' }

So that I can quickly find specific games in the game management page.
![Screenshot_120](https://github.com/idaka123/GameStore/assets/91709267/06a2fd3f-b86a-4975-8d49-e1c03d3ede86)

### Acceptance Criteria
* The search bar should allow users to enter search queries.
* The search functionality should filter and display games based on the search queries.
## Task 3: Update the game list
As an administrator,
I want the game list to be visually appealing and informative,
So that I can easily understand the game details and their status.
![Screenshot_119](https://github.com/idaka123/GameStore/assets/91709267/b82d32d9-5927-4597-b687-dc4eb0491376)
### Acceptance Criteria
* The game list should include a column for the product name.
* The game logo and name should be displayed in the Product Name column.
* The text color in the status column should change based on the status type.
* If the stock column's digit is less than 10, the color should be red; otherwise, it should be blue.
By implementing these updates to the game management page UI,
the administrator will have an improved and efficient experience in managing game products.

## Task 4: Delete 
As an administrator,
I want delete game if I want, using url 'gameDelete?id' with data 
> Header contains Token 
 - First from the token from header we will go to a middleware to authorize token is admin
then
 - We will use the query 
> DELETE FROM Games WHERE id = @id

 - If successful response status(200) and { msg: successful }
 - Else response status(404) and { msg: 'game not found' }
