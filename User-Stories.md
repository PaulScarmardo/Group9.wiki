## User Story 1:
### Approve/Block Seller's Products
As an admin, I would like to be able to approve and block products from sellers to maintain the integrity of the website
### Task Breakdown
1. Create a database table for a seller to store their inventory.   
2. The admin can view a specific seller's inventory, and if the product is approved by the admin, it will simply stay in the inventory table.  
3. For the admin to block a product, we will implement a blocking program using Python.  
3a. The admin can click on a product from a seller's inventory to view it and its description.  
3b. The admin can click on a visible Block button created by HTML.  
3c. The product that has been blocked will be removed from the seller's inventory table.  
3d. The admin will then be redirected back to the seller's inventory table with it refreshed and no longer containing the product that was just blocked.  
3e. The process will be repeated until the admin chooses to exit the table.  
### Acceptance Testing
1. Log in as an admin  
2. Click 'view all products' on the NavBar  
3. Click on a product to inspect  
4. Click 'Block Item' to remove the item from site  
5. Proceed to the other items if the item passes inspection  
  
Status: Incomplete (Admin functionality implemented next sprint)

## User Story 2:
### Search for Different Users
As an admin, I would like to be able to search for different users to either block them or give them new permissions
### Task Breakdown
1. To search for users, we will need to create a database table filled with the users' info: Name, Username, Password, Payment Info, and Shipping Address.  
2. We will use HTML to create a visible search bar for the admin to use.  
2a. The search bar will look for a user based on the Username of the user being searched since usernames are more unique than a user's name. We will use a Python search algorithm to find the user in the table.  
2b. If the user is found, all of the info associated with it will be displayed for the admin to see.  
2c. If the user is not found, the screen will display a message telling the admin that no user with that username was found.  
### Acceptance Testing
1. Log in as an admin  
2. Click the search bar on top of the home page  
3. Type in the email address or the name of a user  
4. Click on any of the users found to view their profile  
  
Status: Incomplete (Admin functionality implemented next sprint)

## User Story 3:
### Add item to Cart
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
4. Decrement the quantity in stock for the item in the inventory database accordingly.  
### Acceptance Testing
1. Log in as a buyer  
2. Find an item to add to cart  
3. Click the 'Add To Cart' button under the item  
4. Click the '+' next to '# in Cart' to increase the quantity of the item in cart  
  
status: **Finished**

## User Story 4:
### Search for an Item
As a buyer, I would like to be able to search for a specific item I want

### Task Breakdown 
1. To search for an item, we will first need a database table to hold all of the items and their properties: Name/ID, Description, and Price.  
2. With the table available, we will use HTML to create the visible search bar for the user to use.  
2a. The search bar will look for an item based on the name of the item and will use a python search algorithm like linear or binary search to find the item in the table.  
2b. If the item is found, all of the properties should be pulled and displayed from the database for the user to view.  
2c. If the item is not found, instead of displaying items, the screen will be empty and display a message telling the user no items with that name were found. 
### Acceptance Testing
1. Log in as a buyer  
2. Click the search bar on top of the store page  
3. Type in the name of the desired item  
4. Click 'Search' next to the search bar  
  
Status: **Finished**

## User Story 5: 
### Adding Item to Site
As a seller, I would like to be able to add an item to the site as a seller with the editable categories Price, Category, Name, Description
### Task Breakdown
1.Create an inventory database for the separate items on the site.  
     1a. The database should include the item name, price, category, and description  
2. Sellers will create an item for the site  
     2a. The item will include the name, price, category, and description  
3. From there the item will be added to the database and the site  
### Acceptance Testing
1. Log in as a seller  
2. Click 'Add New Item' on the menu page  
3. Fill in all the required sections regarding the new product  
4. Click 'Register Product' when done  
  
Status: **Finished**

## User Story 6:
### Changing Item on Site
As a seller, I would like to be able to modify an item I have already put on the site
### Task Breakdown
1. Create an inventory database for the separate items on the site.  
     1a. The database should include the item name, price, category, and description.  
2. We will use HTML to display a search bar  
   2a. Use a python search algorithm to search through the database for the item.  
   2b. If the item is found be display the item and be able to edit it  
   2c. If the item isn't found display an error message    
### Acceptance Testing
1. Log in as a seller  
2. Find the item that needs to be changed under 'Your Products'  
3. Click 'Edit' next to the item  
4. Modify any field that needs to be modified  
5. Click 'Save' when done  
  
Status: **Finished**

## User Story 7:
### Accept Payment
As a seller, I should be able to accept payment from buyers
### Task Breakdown
1. Make sure the corresponding buyer and seller have their credit card accounts linked to a payment API.  
1a. The accounts will be premade accounts that do not utilize real currency.  
2. Upon the buyer purchasing an item, the API should perform the necessary actions to the users' accounts.  
2a. Deduct the product's amount from the buyer's account.  
2b. Deposit the product's amount into the seller's account.  
### Acceptance Testing
1. Log in as a seller  
2. List an item to be sold  
3. Wait for a buyer to purchase the item  
4. Check 'Balance' on the home page to see the change in balance  
  
Status: **Finished**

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
### Acceptance Testing
1. Under the Login page type in the email  
2. Under the Login page type in the password  
3. Click 'Login'  
4. Complete any necessary tasks while logged in  
5. Click 'Logout' on the NavBar  
  
Status: **Finished**

## User Story 9:
### Return Product
As a buyer, I would like to be able to return a product that I have purchased previously and receive refund
### Task Breakdown
1. Ensure the existence of an order history database. This database should contain: username, item ID, quantity, and date.  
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
7. Deduct the appropriate amount of money from the seller's account with the payment API and return that amount back to the buyer.
### Acceptance Testing
1. Log in as a buyer  
2. Click 'Orders' on the NavBar  
3. Find the product to be returned under 'Your Orders'  
4. Click 'Return Product' next to the product  
  
Status: **Finished**

## User Story 10:
### Checkout
As a buyer, I would like to be able to purchase everything that I have in my shopping cart
### Task Breakdown
1. Ensure the existence of a shopping cart database. This database should contain entries for username, item ID, and quantity.  
2. Implement a way for the buyer to view their cart (user story 11).  
3. Implement a checkout button on the view shopping cart page.  
4. Perform the necessary operations when the user chooses to checkout.  
4a. For each item that the buyer has bought, deduct the product's amount from the buyer's payment account and deposit into the seller's account through the payment API.  
4b. Clear all entries in the cart database belonging to the current buyer's username.  
5. Display a thank you message on the screen at the end of the process.  
### Acceptance Testing
1. Log in as a buyer  
2. Click 'Cart' on the NavBar  
3. Click 'Check out'  
4. Fill in address and phone number on the Check Out Form  
5. Click 'Check out' again on the Check Out Form  
  
Status: **Finished**

## User Story 11:
### View Shopping Cart
As a buyer, I would like to be able to view everything that I have in my shopping cart
### Task Breakdown
1. Ensure the existence of a shopping cart database. This database should contain entries for username, item ID, and quantity.  
2. Implement a button on the main page that allows the buyer to view contents in their shopping cart.  
3. Display the content of the buyer's cart upon request.  
3a. For each entry in the shopping cart database that matches the buyer's username, search for the item ID in the inventory database and display all relevant details regarding the product.  
### Acceptance Testing
1. Log in as a buyer  
2. Click 'Cart' on the NavBar  
  
Status: **Finished**

## User Story 12:
### Remove Item from Cart
As a buyer, I would like to be able to remove items that I have in my shopping cart
### Task Breakdown
1. Ensure the existence of a shopping cart database. This database should contain entries for username, item ID, and quantity.  
2. Implement a way for the user to be able to view their shopping cart (User story 11).  
3. Implement a checkbox next to each item being displayed when the user is viewing their cart.  
4. Implement a button for remove item from cart at the bottom of the page.
5. Upon selecting and clicking the button, perform the necessary operations for each item that is selected.  
5a. If the quantity for the item in the buyer's cart is not 1, decrement the quantity by 1. Else, remove the entry for the item in the shopping cart database.  
5b. Increment the quantity in stock for the item in the inventory database by 1.
### Acceptance Testing
1. Log in as a buyer  
2. Find the item to be removed from cart through either searching or navigating the store page  
3. Click the '-' icon under the item until the desired quantity of that item in cart is reached  
  
Status: **Finished**

## User Story 13:
### View Order History
As a user, I would like to be able to view the order histories for purchases that are relevant to my interest
### Task Breakdown
1. Ensure the existence of an order history database. This database should contain: username, item ID, quantity, and date.  
2. Implement a button on the main page of the website that allows each user to view order history.  
3. Depending on the user type, display the appropriate order history including details regarding the buyer and seller's username, item's ID and its details obtained from the inventory database, quantity purchased, and date purchased.  
3a. If the user is an admin, iterate through the order history database and display the 20 most recent transactions.  
3b. If the user is a seller, iterate through the order history database and display all transactions belonging to the seller's username.  
3c. If the user is a buyer, iterate through the order history database and display all transactions belonging to the buyer's username.
### Acceptance Testing
1. Log in as any type of user  
2. Depending on the user type:  
2a. For buyers, Click 'Orders' on the NavBar  
2b. For sellers, Click 'History' on the NavBar  
2c. For admins, Click 'Orders' on the NavBar  

Status: **Finished**