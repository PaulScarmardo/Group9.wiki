## User Story 1:
### Approve/Block new products
As an admin, I would like to be able to approve and block new products from sellers to maintain the integrity of the website
### Task Breakdown

## User Story 2:
### Search for different users
As an admin, I would like to be able to search for different users to either block them or give them new permissions

## User Story 3:
### Add item to cart
As a buyer, I would like to have an option to add an item to my shopping cart, which I can use to purchase a number of items at once
### Task Breakdown
1. Create a database that stores data on users' shopping carts. The table should hold: username, item ID, and quantity.  
2. Implement a way using Python for users to be able to add items to cart.  
2a. Next to each product that is being displayed on site, implement a checkbox that allows user to select the product.  
2b. At the bottom of the display page, have a button that the user can click to add all of the selected items to cart.  
3. Upon the user adding an item (or items) to cart, modify the shopping cart database.  
3a. For each item that is being added, search through the database to determine whether the user has previously added the item to their cart.  
3b. If the corresponding item is found under the username, simply increment its quantity by 1.  
3c. If the item is not found, insert a new entry in alphabetical/increasing order based on usernames then item ID.  

## User Story 4:
### Search for an item
As a buyer, I would like to be able to search for a specific item I want

## User Story 5: 
### Adding Item to Site
As a seller, I would like to be able to add an item to the site as a seller with the editable categories Price, Category, Name, Description

## User Story 6:
### Changing Item on Site
As a seller, I would like to be able to modify an item I have already put on the site

## User Story 7:
### Accept Payment
As a seller, I should be able to accept payment from buyers

## User Story 8:
### Login/Logout
As a user, I would like to be able to login to my account using a username and password and logout after finishing my tasks

## User Story 9:
### Return Product
As a buyer, I would like to be able to return a product that I have purchased previously and receive refund
### Task Breakdown
1. Ensure the existence of an order history database. This database should contain: username, item ID, quantity, payment used, and date.  
2. Implement a button on the main page that gives users the option to return products.  
3. Upon clicking the button, all previous purchases made by the user will be displayed on the screen.  
3a. For each entry in the order history database that matches the user's username, display the item ID, item description (which can be obtained by searching for the item ID in the inventory database), quantity purchased, payment used, and date purchased.  
4. implement a radio button next to each purchase that the user can select to return.
5. 
upon clicking that button, the user will be given a list of all the items that the user has previously bought
^ this is done by searching through the order history database and finding all matches for that username
once the user has selected an item, the request will be added to the messages database with the request, the buyer's username and the seller's username.
Once the seller logs on, they will be prompted by the request and the request will be removed from the messages database. 
The seller must then select OK to refund the purchase and the approval will then be added to the messages database for when the buyer logs on next time.