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
3a. For each item that is being added:  
* Search through the database to determine whether the user has previously added the item to their cart.  
* If the corresponding item is found under the username, simply increment the quantity by 1.  
* If the item is not found, insert a new entry.  
3b. If inserting a new entry, insert the entry in alphabetical/increasing order based on usernames then item ID.  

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
have an order history database
have a button for return a product on site
upon clicking that button, the user will be given a list of all the items that the user has previously bought
^ this is done by searching through the order history database and finding all matches for that username
once the user has selected an item, the request will be added to the messages database with the request, the buyer's username and the seller's username.
Once the seller logs on, they will be prompted by the request and the request will be removed from the messages database. 
The seller must then select OK to refund the purchase and the approval will then be added to the messages database for when the buyer logs on next time.