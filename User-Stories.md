## User Story 1:
### Approve/Block new products
As an admin, I would like to be able to approve and block new products from sellers to maintain the integrity of the website
### Task Breakdown
1. Create a database table for a seller to submit their prospective products for an admin's approval so each product can be approved/blocked before they are added to the seller's inventory, which will have a separate database table created for it.  
2. Implement an approval/blocking program using Python.  
2a. The program will display the table of new product(s) that need to be approved/blocked.  
2b. The admin can then click on a specific product to view details about it that will be included by the seller, and the program will display these details.  
2c. The admin can then click on a visible Approve or Block button created by HTML.  
2d. If the admin approves the product, it will be added to the seller's inventory table, but if the admin blocks the product, it will not be added to the seller's inventory table.  
2e. The product that has been approved/blocked will be removed from the prospective products table.  
2f. The admin will then be redirected back to the prospective products table with it refreshed and no longer containing the product that was just approved/blocked.  
2g. The process will be repeated until the admin chooses to exit the table.  
3. Once the admin approves/blocks all the prospective products in the table, the admin will be redirected to the home page and a message will appear saying that the prospective products table has been cleared.  

## User Story 2:
### Search for different users
As an admin, I would like to be able to search for different users to either block them or give them new permissions
### Task Breakdown
1. To search for users, we will need to create a database table filled with the users' info: Name, Username, Password, Payment Info, and Shipping Address.  
2. We will use HTML to create a visible search bar for the admin to use.  
2a. The search bar will look for a user based on the Username of the user being searched since usernames are more unique than a user's name. We will use a Python search algorithm to find the user in the table.  
2b. If the user is found, all of the info associated with it will be displayed for the admin to see.  
2c. If the user is not found, the screen will display a message telling the admin that no user with that username was found.  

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

### Task Breakdown 
1. To search for an item, we will first need a database table to hold all of the items and their properties: Name/ID, Description, and Price.  
2. With the table available, we will use HTML to create the visible search bar for the user to use.  
2a. The search bar will look for an item based on the name of the item and will use a python search algorithm like linear or binary search to find the item in the table. 
2b. If the item is found, all of the properties should be pulled and displayed from the database for the user to view.  
2c. If the item is not found, instead of displaying items, the screen will be empty and display a message telling the user no items with that name were found. 

## User Story 5: 
### Adding Item to Site
As a seller, I would like to be able to add an item to the site as a seller with the editable categories Price, Category, Name, Description
### Task Breakdown
1.Create an  item database for the separate items on the site.  
     1a. The database should include the item name, price, category, and description  
2. Sellers will create an item for the site  
     2a. The item will include the name, price, category, and description  
3. From there the item will be added to the site  

## User Story 6:
### Changing Item on Site
As a seller, I would like to be able to modify an item I have already put on the site
### Task Breakdown
1. Create an item database for the separate items on the site.  
     1a. The database should include the item name, price, category, and description.  
2. Use a python search algorithm to search through the database for the item.  
     2a. Be able to access the database and be able to change everything about the item.  

## User Story 7:
### Accept Payment
As a seller, I should be able to accept payment from buyers

## User Story 8:
### Login/Logout
As a user, I would like to be able to login to my account using a username and password and logout after finishing my tasks

### Task Breakdown
1. We will start off by creating a database table for users that holds: Name, Username, Password, Payment Info, and Shipping Address.  
2. After creating the table to hold users, we will implement a simple login menu using python.  
2a. The menu will prompt the user to enter their username and password.  
2b. Upon entering, the program will use a search algorithm like linear or binary search to efficiently search the database for a matching username and password.  
2c. If it cannot find the matching pair, it will error out notifying the username or password was wrong.  
2d. It will then repeat this process until the condition is met. 
3. If condition is met, direct user to login page 

## User Story 9:
### Return Product
As a buyer, I would like to be able to return a product that I have purchased previously and receive refund
### Task Breakdown
1. Ensure the existence of an order history database. This database should contain: username, item ID, quantity, payment used, and date.  
2. Implement a button on the main page that gives users the option to view order history.  
3. Upon clicking the button, all previous purchases made by the user will be displayed on the screen.  
3a. For each entry in the order history database that matches the user's username, display the item ID, item description (which can be obtained by searching for the item ID in the inventory database), quantity purchased, payment used, and date purchased.  
4. Implement a radio button next to each purchase for the user to select and a confirm button at the bottom of the page.  
5. Upon clicking the confirmation button, prompt the user on a new page for the quantity of that item they wish to return.  
5a. Implement a textbox that allows the user to enter the amount that they wish to return.  
5b. Perform validation checks for the amount entered (must be a positive int, must not exceed the amount purchased, etc.).  
6. Modify databases accordingly.  
6a. Decrement the purchased quantity in order history database accordingly.  
6b. Increment the stock quantity in inventory database accordingly.

## User Story 10:
### Checkout
### Task Breakdown

## User Story 11:
### View Shopping Cart
### Task Breakdown

## User Story 12:
### Remove Item from Cart
### Task Breakdown

## User Story 13:
### Create Account
### Task Breakdown