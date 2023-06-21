# As an administrator of the game store web app, I want to update the game management page UI, so that I can efficiently manage the game products.



## Task 1: Update the search bar
As an administrator,
I want an improved search bar functionality,
So that I can quickly find specific games in the game management page.

### Frontend 

![Screenshot_120](https://github.com/idaka123/GameStore/assets/91709267/06a2fd3f-b86a-4975-8d49-e1c03d3ede86)

With 2 main part, this function contain search bar and popper to show search result

1. Search bar: no need to limit the text length, Make sure the length input is not cause the breaking layout
 * Every time user input, there are a debounce function to wait about .5s to call the api(if the user continuously input text the function will keep waiting til .5s without received any new input value) then call the API `game/getByName` and wait for the response

2. Search result popper: the popper show the list game data from API response
 * When received response with 
     > Status 200, the popper will render the list search result attach with the data response`(gameName, gameImg)`
     > Status 404, the popper will render the message `Game Not Found`

 * When user click into the game at popper, that game's data will be store at redux store as a caches, for the next time when user click into the search input, the popper will automatically show the history game that user clicked
 
### Backend
1. The URL request will contain either `game/get` or `game/getById` or `getByName`
2. On receipt of the URL containing `game/get`, check whether the query string contains the parameter `limit`. 
   - If there is the `limit` parameter, then execute this query into the database:
     >"Select * from Games limit ?"
   - If not, then execute this query into the database:
     >"SELECT * FROM Games"
3. On the receipt of URL containing `game/getById`, check whether the query string contains the `id` parameter
   - If there is, then execute this query into the database:
     >SELECT * FROM Games WHERE id = ?
   - If there is not, return a response with status `404` and `{ message: 'The Game not found' }`
4. On receipt of the URL containing `game/getByName`, check whether the query string contains the parameter `name`
   - If there is, then execute this query into the database:
     > SELECT * FROM Games WHERE game_name = ?
   - If there is not, return a response with status `404` and `{ message: 'The Game not found' }`
### Acceptance Criteria
* The search bar should allow users to enter search queries.
* The search functionality should filter and display games based on the search queries.
## Task 2: Update the game list

### Frontend
* Template
  ![image](https://github.com/idaka123/GameStore/assets/75541791/aee58405-7f56-4676-accd-e8d84e4f1ac5)
* currently
  ![image](https://github.com/idaka123/GameStore/assets/75541791/86bcf5bb-5ee7-45a2-8316-b14976beac88)
  
The Game List Management Page consists of the following components:
   1. Header Title: `Game Management`
   2. Action: containing 
      * Filter: get all the games follow specific platform (`'PC', 'PlayStation', 'Xbox', 'Nintendo', 'Mobile', 'VR', 'Other`) 
      * Sort: `('Sort by Name', 'Sort by Date Decs', 'Sort by Date Acs', 'Last Edited')`
      * Search: Search the game follow it's name [...more](https://github.com/idaka123/GameStore/wiki/UI(ADMIN)-Game-management-page#task-1-update-the-search-bar)
      * Add new Game: Button with color `var(--first-color)` using the Button Component have been setup in source [...more](https://github.com/idaka123/GameStore/wiki/UI(ADMIN)-Game-management-page#task-5-create-game-insert-game)
   3. Game List: Displays the list of games currently stored. It consists of a table with columns for
      - Game Information: 
        * Image 
        * Platform: get data from platform column from database in Game table
        * Title: in this format `game name/brand`
        * Description: get data from description column from database in Game table
        * CreateDate
        * ModifyDate
        * Setting button: Click on this button it will show up a new modal for editing the selected game
![image](https://github.com/idaka123/GameStore/assets/75541791/591ec4df-7843-4cbb-a3e0-b80c5b62787a)

     - Revenue for game:
        * Monthly:
        * Daily:
     
     - Price and stock


   4. 
   5. Add New Game Form: Allows administrators to add a new game to the list. It includes input fields for the game's title and genre, along with an "Add Game" button.

### Usage
   
   1. Viewing Game List
Upon opening the Game List Management Page, the existing list of games will be displayed in the table under the "Game List" section. Each row represents a game and includes the following information:

   2. [Adding Game](https://github.com/idaka123/GameStore/wiki/(ADMIN)-Game-management-page#task-5-create-game-insert-game)
 
   3. [Delete a Game](https://github.com/idaka123/GameStore/wiki/(ADMIN)-Game-management-page#task-3-delete)

   4. [Editing a Game](https://github.com/idaka123/GameStore/wiki/(ADMIN)-Game-management-page#task-4-edit-game-lists)



## Task 3: Delete.

### Frontend 

1. Deleting the game follow the steps below:

2. Call the API request function:
 
   * Using url : `game/delete?id`
   * Wait for the response and render the `{ msg }` base on its status `200, 404, 401`
   
### Backend

1. Middleware:

    * If token provided is invalid then return the response with status(401) and json { msg: 'Token is invalid' } 
    * Else decode token to get the username from token then active the controller game editing
2. Game edit 
  
   * Check whether the request is created by admin users or not base on the username returned from middleware
     > Using the query `SELECT * FROM ${process.env.DATABASE_NAME}.Admins WHERE username = @username`
     
     > If not the admin, then return response with `status(401)` and json `{ msg : 'Access denied. User not authorized.'}`

   * If the request is from admin, then check the game exist base on the id from param 
     > Using this query `SELECT * FROM ${process.env.DATABASE_NAME}.Games WHERE id = @id`
   
   * First check if the game already existed in the database 
     > SELECT * FROM ${process.env.DATABASE_NAME}.Games WHERE id = @id
   * If the result is empty then return a response with status(404) and json `{ msg: 'game does not exist'}`
   * Else execute this query
     > DELETE FROM ${process.env.DATABASE_NAME}.Games WHERE id=@id
   * If delete successfully, return the response with `status(200)` and `msg: 'Delete successfully'`

     > In case the server is down response `status(500)` with error data 

  




* A request with url `delete?id` will be sent to backend with data header { token }
* Check the token through the middleware 
* If token provided is invalid then return the response with status(401) and json { msg: 'Token is invalid' } 
* Else decode token to get the username from token then active the controller game deleting



## Task 4: Edit game lists.

### Frontend 
![image](https://github.com/idaka123/GameStore/assets/75541791/798a19a7-91e6-4cc8-b9bb-e0c382d1c743)

Having two main sections game revenue and game details

1. Editing the game information follow the steps below:
   * Click the edit icon at the end of each game row 
      > The edit modal will show up
   * Click into some of them to edit
      > Each input field having it's old value
   * Click the Submit button to complete the modify process
    

2. Call the API request function:
 
   * Using url : `game/edit?id` with the data body is only contain the data user've just modify, ex: `{ game_name: 'DMC',... }`
   * Wait for the response and render the `{ msg }` base on its status `200, 404, 401`
   
### Backend

1. Middleware:

* If token provided is invalid then return the response with status(401) and json { msg: 'Token is invalid' } 
* Else decode token to get the username from token then active the controller game editing
2. Game edit 
  
   * Check whether the request is created by admin users or not base on the username returned from middleware
     > Using the query `SELECT * FROM ${process.env.DATABASE_NAME}.Admins WHERE username = @username`
     
     > If not the admin, then return response with `status(401)` and json `{ msg : 'Access denied. User not authorized.'}`

   * If the request is from admin, then check the game exist base on the id from param 
     > Using this query `SELECT * FROM ${process.env.DATABASE_NAME}.Games WHERE id = @id`
    
     > If the game does not exist then response `status(404)` with data `{ msg: 'Game not found' }`

   * If exist game on database then process a function to filter the data have been change from frontend to update into a query request to database
     > using this query `UPDATE Games SET ${queryUpdate} WHERE id=${id}`

     > `queryUpdate` is the data filtered after the filter function

   * Retrieve information from the request body `{ game_name, ... }` and update the database with the corresponding id in the url.


![image](https://github.com/idaka123/GameStore/assets/88271496/862fd8d1-b635-4a6f-89a5-88e49f054505)
![image](https://github.com/idaka123/GameStore/assets/88271496/edd199dd-c4a2-4846-8d0c-225acb3f101d)
* If the query is successful, then return 'successful update' message with status 200
![image](https://github.com/idaka123/GameStore/assets/88271496/b1cd8566-c956-4d6f-a499-4cd0d5ea9f46)
* If not, return the ‘Server Error’ message with status 500
![image](https://github.com/idaka123/GameStore/assets/88271496/969ca029-f52b-42de-98d0-ac99a4635931)
* If the request is not from admin, then return the message 'Access denied. User is not authorized.' with status 401
![image](https://github.com/idaka123/GameStore/assets/88271496/34fafb2a-2512-4217-9e08-05ddb433126b)


## Task 5: Create Game (Insert Game).

### Frontend 

1. Create a new game follow the steps below:
   * Click the Import Button
      > The modal will show up, modal contains input fields base on edit modal, contain `Name`, `Release Date`, `Developer`, `Price`, `Genre`, `Platform`, `Description`, `Image`, `Video`

      > Genre is accepts only one of these data (`Action`,`Adventure`,`Role-playing`,`Simulation`,`Strategy`,`Sports`,`Rhythm`,`Other`)
      
      > `Platform` is accepts only one of these data (`PC`,`PlayStation`,`Xbox`,`Nintendo`,`Mobile`,`VR`,`Other`)

      > `Image` is accepts file png, 

   * Click into some of them to edit
      > Each input field having it's string type except `Video` and `Image` having type of file

      > Maximun 5 images and 1 video for a game data

   * Click the Submit button to complete the import process
    

2. Call the API request function:
 
   * Using url : `game/insert` with the data body is only contain the data user've just input, ex: `{ game_name: 'DMC',... }`
   * Wait for the response and render the `{ msg }` base on it's status `200, 404, 401`
   
### Backend

1. Middleware:

   * If token is provided is invalid then response with `status(401)` with data `{ msg: 'Token is invalid' }`
   * Else decode token to get the username from token then active the controller game editing
2. Game Inserting (Game Creating) 
  
   * Check whether the request is created by admin users or not base on the username returned from middleware
     > Using the query `SELECT * FROM ${process.env.DATABASE_NAME}.Admins WHERE username = @username`
     
     > If not the admin response `status(401)` with the `{ msg : 'Access denied. User not authorized.'}`

   * If the request is from admin then process a function to filter the data have been change from frontend to update into a query request to database
     > using this query `INSERT INTO Games (game_name, release_date, developer, rating, price, genre, platform, description) VALUES (@game_name, @release_date, @developer, @rating, @price, @genre, @platform, @description)`
    
   * Retrieve information from the request body `{ game_name, ... }` and update the database with the corresponding id in the url.

     > Response `status(200)` with data `{ msg : 'Game created successfully' }`  

     > incase the server is down response `status(500)` with error data 
