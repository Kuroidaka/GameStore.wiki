# [Authenticate :](https://github.com/idaka123/GameStore/wiki/(Customer)-Authenticate)

* To allow new users to register for an account, create a registration form that collects necessary information such as name, email, and password. Add validation to ensure the input is correct. Provide a registration button to submit the form.

* Create a login form for existing users to access their accounts. The form should prompt users to enter their username/email and password. Implement the necessary logic to authenticate the user and grant access to their account upon successful login.

* Implement password reset functionality by providing a "Forgot Password" link or button. When clicked, users should be prompted to enter their registered email address. Send a password reset email to the user with a unique link. Upon clicking the link, users should be directed to a password reset form where they can set a new password.

# [PDP (Product Detail Page):](https://github.com/idaka123/GameStore/wiki/(Customer)PDP-(Product-Detail-Page))

### Display

* Display visually appealing images, videos, and descriptions on the PDP to attract customers. Use image and video embedding techniques to showcase the game's content.

* Allow customers to review and rate the game by providing a review section or a rating system. Users should be able to submit their reviews and ratings, and they should be displayed on the PDP.

* Show game variants (different platforms) and their availability. Display the available options and provide a way for users to select their preferred platform.

* Provide detailed game images, allowing users to zoom in or view different angles. If available, embed the game trailer video for users to watch.

### Booking 

* Include a "Book now" button on the PDP to allow users to directly add the product to the cart. When clicked, the game should be added to the cart.

* Allow users to select the game platform and specify quantities before adding to the cart.

* Prompt the customer to select the desired rental duration (e.g., 3 days) upon clicking the "Book now" button.

* Validate the availability of the game for the selected duration and display a confirmation message if the booking is successful.

### Product Reviews and Ratings:

* Display customer reviews and ratings for the product on the PDP. Show both the average rating and individual reviews.

* Implement sorting options for reviews based on relevance, date, or helpfulness.

* Allow users to submit their own reviews and ratings for the product.

### Related Games and Recommendations:

* Show related or recommended products based on the current game or user's browsing history. Implement algorithms or recommendation systems to generate relevant suggestions.

### Social Sharing and Wishlist:

* Include social media sharing buttons on the PDP to allow users to share the product with their friends or followers.

* Allow users to add the game to their wishlists of favorite by click into the heart Icon on top of the game images


### Loyalty Points:

* Create a system to track and accumulate loyalty points for each rental made by the customer.

* Display the customer's current loyalty points balance on the PDP.

* Retrieve the loyalty points information from a database and render it dynamically on the PDP.

### Loyalty Discounts:

* Identify customers who qualify for loyalty discounts based on their accumulated points or membership status.

* Calculate the discounted price for eligible customers on the PDP.

* Highlight the applied discount and the resulting savings to encourage bookings.

### Discount Code Application:

* Provide an input field on the PDP where customers can enter a discount code.

* Implement validation logic to verify the code's validity.

* Apply the corresponding discount to the game rental price if the code is valid.

* Display the discounted price and indicate the applied discount on the PDP

# PLP (Product List Page)

#### Display Products:

* Retrieve and display a list of products:
* Implement logic to retrieve products from the database based on specific criteria such as category, filters, or search queries.
* Display product images, titles, prices, and brief descriptions for each product.
* Render the product list on the PLP.

#### Sorting and Filtering:

* Allow users to sort products:
* Provide sorting options such as price, date added, or relevance.
* Implement the necessary logic to sort the product list based on the selected criteria.
* Update the displayed product list dynamically when sorting options are applied.

### Provide filter options:
* Implement filter options based on attributes like genre, brand, platform, tag, etc.
* Allow users to select filters to refine the product list according to their preferences.
* Apply the selected filters and update the displayed product list accordingly.

### Pagination and Load More:

* Split the product list into multiple pages:
* Determine the number of products to display per page.
* Implement pagination to split the product list into multiple pages.
* Display navigation buttons or links to allow users to move between pages.

### Offer a "Load More" button:
* Implement a "Load More" button at the end of each page or use infinite scrolling.
* When clicked or scrolled, dynamically load additional products without reloading the entire page.
* Continuously load more products until the entire product list is displayed.



### Wishlists and Favorites:

* Allow users to add products to their wishlists or favorites:
* Implement options for users to add products to their wishlists or favorites.
* Provide intuitive UI elements, such as a heart icon, to indicate wishlist or favorite status.
* Allow users to click the icon to add or remove products from their wishlists or favorites.

# User Profile:

### User Dashboard

* Provide a personalized dashboard where users can access and manage their profile information and settings

* Create a dashboard page that serves as the main entry point for the user's profile.

* Design the dashboard layout to include various sections and options for managing user information and settings.

### Profile Information:

* Allow users to view and update their personal details such as name, email address, contact information, and profile picture:

* Create a profile page where users can view their current profile information.

* Include editable fields or forms to enable users to update their personal details.

* Implement form validation to ensure the accuracy and completeness of the entered information.

### Password Management:

* Enable users to change their password and implement security measures like password strength validation:

* Provide a password change form within the user profile settings.

* Implement password strength validation to guide users in creating a secure password.

* Verify the current password before allowing users to set a new password.

### Verify the current password before allowing users to set a new password.

* Provide options for users to customize their account preferences, such as language, notification settings, and communication preferences:

* Create a preferences section within the user profile settings.

* Create a preferences section within the user profile settings.

* Store the selected preferences in the database and apply them throughout the user's experience.

### Order History:

* Display a list of past orders or rentals made by the user, including details such as order date, items rented, and order status:

* Retrieve the user's order history from the database based on their account.

* Design a page or section to present the order history information in a clear and organized manner.

* Include filters or sorting options to allow users to search or navigate through their order history.

* Implement links or buttons to view detailed order information, invoices, and receipts for each order.

### Wishlist and Favorites:

* Enable users to create and manage wishlists or favorite lists for games or products they are interested in:

* Provide an interface within the user profile to create and manage wishlists or favorite lists.

* Implement functionality to add or remove items from the wishlist or favorites.

* Store the wishlist or favorites data in the database and associate it with the user's account.

### Loyalty Points and Rewards:

* Display the user's loyalty points balance and transaction history:

* Retrieve the user's loyalty points balance and transaction history from the database.

* Design a section within the user profile to show the loyalty points balance.

* Implement a list or table to display the transaction history, including earned or redeemed points.

* Show information about available rewards or benefits based on loyalty points earned:

* Retrieve the available rewards or benefits from the database.

* Display the rewards or benefits that users can claim based on their accumulated loyalty points.

* Include details and instructions on how users can redeem their loyalty points for rewards or benefits.

# About us

### Team Members:

* Introduce key team members or founders of your organization:

* Create a section on the About Us page dedicated to introducing team members.

* For each team member:
> Include their name, role, and a brief description of their expertise or contributions.

> Optionally, include photos of team members.

> Optionally, include links to their social media profiles.

### Mission and Vision:

* Clearly state your organization's mission and vision statements:

* Include a section on the About Us page to clearly state your organization's mission and vision.

* Write a concise and compelling statement that expresses the purpose and goals of your organization.

* Use clear language to explain how your organization strives to make a difference in its field or industry.

### Contact Information:

* Include your contact details:

* Create a section on the About Us page to provide your contact information.

* Include details such as a contact form, email address, phone number, or physical address.

* Ensure the contact information is easily visible and accessible to users.

* Consider using icons or graphics to enhance the visual appeal and usability of the contact details.

### Encourage users to reach out:

* Include a call-to-action or message that encourages users to reach out with inquiries, partnership opportunities, or feedback.

* Express openness and willingness to engage with users and stakeholders.

* Consider including a dedicated contact page or form for users to submit inquiries or messages directly.

### Implementation Tips:

* Design the About Us page with an appealing layout and typography that reflects your organization's branding and identity.

* Use appropriate formatting and styling to make the information easily readable and scannable.

* Consider using images, icons, or illustrations to enhance the visual appeal and engagement of the page.

* Ensure the About Us page is accessible on different devices and screen sizes.

* Test the contact form or contact information to ensure it is functioning correctly and inquiries can be received.

* Regularly review and update the About Us page to reflect any changes or new team members in your organization.

# [Home page](https://github.com/idaka123/GameStore/wiki/(Customer)-Home-Page) 

### Promotional Banners or Sliders:

* Feature visually appealing banners or sliders:

* Identify current promotions, new games, or important announcements that you want to showcase.

* Design visually appealing banners or sliders that highlight these promotions or announcements.

* Include captivating images or graphics related to the featured content.

* Add persuasive and concise messages to encourage users to take action, such as making a purchase or exploring further.

### Product or Service Highlights:

* Showcase key products or services:
* Choose the key products or services that you want to highlight on the homepage.
* Create a visually appealing section or grid layout to showcase these products or services.
* Include high-quality product images or service representations.
* Write concise descriptions that highlight the unique features and benefits of each product or service.
* Place prominent calls-to-action (CTAs) that lead users to explore further or make a purchase.


### Featured Content or Blog Posts:
* Highlight selected content pieces:
* Identify valuable content pieces such as blog posts, articles, or videos that you want to feature on the homepage.
* Display preview snippets or excerpts of the content pieces to provide a glimpse of what users can expect.
* Include eye-catching visuals or thumbnails related to the featured content.
* Add a "Read More" button or link that directs users to the full content for further reading.

### Testimonials or Customer Reviews:
* Include testimonials or reviews from satisfied customers:
* Collect testimonials or reviews from satisfied customers who have used your products or services.
* Choose excerpts or full testimonials that highlight positive experiences and feedback.
* Display the testimonials or reviews along with the customers' names and optionally, their photos.
* Design a visually appealing section or carousel to showcase the testimonials.
* Consider adding a CTA or link that encourages users to explore or make a purchase based on the positive reviews.

### Implementation Tips:
* Ensure the homepage design is visually appealing, user-friendly, and consistent with your brand identity.
* Use high-quality images, graphics, and typography to enhance the visual appeal of the promotional banners, product highlights, and featured content.
* Optimize the placement of CTAs to guide users towards desired actions, such as making a purchase or reading more content.
* Keep the messages and descriptions concise, clear, and compelling to capture users' attention and encourage engagement.
* Regularly update the content of the promotional banners, product highlights, and featured content to keep the homepage fresh and relevant.
* Pay attention to responsive design to ensure the homepage functions well on different devices and screen sizes.
* Monitor user engagement and conversion rates to evaluate the effectiveness of the implemented elements and make adjustments as needed.

# [Cart:](https://github.com/idaka123/GameStore/wiki/(Customer)-Cart) 

### Cart Summary:
* Display a summary of the games in the cart:
* Retrieve the games added to the cart by the user.
* Display the titles, cover images, rental duration, and pricing for each game.
* Calculate and show the total number of games in the cart.
* Calculate and display the subtotal cost of the rental based on the selected rental duration and pricing.

### Modify Cart:
* Allow users to modify the cart:
* Implement options for users to adjust the rental duration for each game in the cart.
* Update the total cost of the rental accordingly when the rental duration is modified.
* Provide a "Remove" or "Delete" option for users to remove games from the cart.

### Quantity Management:

* Allow users to modify the quantity of games in the cart:
* Implement buttons or input fields to increase or decrease the quantity of games.
* Handle multiple copies of a game in the cart appropriately, considering availability and rental limitations.

### Rental Duration:

* Display the selected rental duration for each game in the cart:
* Retrieve and display the rental duration selected by the user for each game in the cart.
* Provide options for users to change the rental duration if allowed for the specific game.

### Cart Subtotal and Total:
* Show the subtotal cost for the games in the cart:
* Calculate and display the subtotal cost for the games in the cart, taking into account the rental duration and pricing.

### Promotions and Discounts:
* Apply promotions and discounts automatically:
* Implement the logic to apply any relevant promotions or discounts to the cart based on the items and their conditions.
* Reflect the adjusted pricing in the cart, including the savings or discount amount applied.
* Display any applicable taxes, fees, or additional costs to calculate the total cost of the rental.

###  Continue Shopping:

* Provide a "Continue Shopping" button:
* Include a clearly visible and easily accessible button that allows users to return to the game catalog or browse other sections of the website.

### Proceed to Checkout:
* Include a "Proceed to Checkout" button:
* Place a clear and prominent button on the cart page that users can click to proceed to the checkout process.
* When clicked, direct users to the checkout page to complete the booking process.

### Save Cart:
* Allow users to save the cart for later:
* Implement the functionality for users to save their cart for future reference.
* Provide options for users to sign in or create an account to save the cart across different devices.

# [Wish List](https://github.com/idaka123/GameStore/wiki/(Customer)-Wish-List-page)

* Adding a Game to the Wishlist: Users can add games to their wishlist by providing the gameId. The code checks if the user has a wishlist and either creates a new wishlist or adds the game to the existing wishlist. If the game is already in the wishlist, an error response is returned.

* Removing a Game from the Wishlist: Users can remove games from their wishlist by providing the gameId. The code checks if the user has a wishlist and removes the game from the wishlist if it exists. If the game is not found in the wishlist, an error response is returned.

