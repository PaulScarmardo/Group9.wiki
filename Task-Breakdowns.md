# This is for Task Breakdowns
## Login/Logout 
1. We will start off by creating a database table for users that holds: Name, Username, Password, Payment Info, and Shipping Address.  
2. After creating the table to hold users, we will implement a simple login menu using python.  
2a. The menu will prompt the user to enter their username and password.  
2b. Upon entering, the program will use a search algorithm like linear or binary search to efficiently search the database for a matching username and password.  
2c. If it cannot find the matching pair, it will error out notifying the username or password was wrong.  
2d. It will then repeat this process until the condition is met. 
3. If condition is met, direct user to login page 

## Search for an Item 
1. To search for an item, we will first need a database table to hold all of the items and their properties: Name/ID, Description, and Price.  
2. With the table available, we will use HTML to create the visible search bar for the user to use.  
2a. The search bar will look for an item based on the name of the item and will use a python search algorithm like linear or binary search to find the item in the table. 
2b. If the item is found, all of the properties should be pulled and displayed from the database for the user to view.  
2c. If the item is not found, instead of displaying items, the screen will be empty and display a message telling the user no items with that name were found. 

## Approve/Block New Products from Sellers
1. There will need to be a database table created for sellers to submit their prospective products for admins' approval because each of these products needs to be approved or blocked by an admin before they can be added to the sellers' inventory, which will have a separate database table created for it.
2. Once the table for sellers' submissions is created, we can implement an approval/blocking program using Python.
2a. The program will display the table of new products that need to be approved/blocked.
2b. Once the admin clicks on a specific product to view details about it, the program will display all of the details associated with it (included by the seller).
2c. Then the admin can click on a visible Approve or Block button created by HTML to approve/block the product (the button will only be visible once the prospective product is clicked on for viewing its details).
2d. If the admin chooses to approve the product, it should be added to the seller's inventory.
2e. If the admin chooses to block the product, it should not be added to the seller's inventory.
2f. After the admin approves/blocks the product, they will be redirected back to the prospective products table that contains all of the products that need to be approved/blocked. 
2g. Then the newly approved/blocked product will be removed from the prospective products table, and the program will then refresh the table and display the product(s) that still need to be approved/blocked.
2h. This process will be repeated until the admin chooses to exit the table.
3. Once the admin approves/blocks all prospective products in the list, they will be redirected to the home page and a message will appear telling them that they cleared the prospective products table.

## Search for Different Users
1. 1. To search for users, there will need to be a database table filled with the users' info: Name, Username, Password, Payment Info, and Shipping Address.
1. 2. We will use HTML to create a visible search bar for the admin to use.
1. 2a. The search bar will look for a user based on the Username of the user (since it's more unique than their Name) and will use a Python search algorithm to find the user in the table.
1. 2b. If the user is found, all of the info associated with it will be displayed for the admin to see.
1. 2c. If the user is not found, the screen will not display the user's info, but it will display a message telling the admin that no user with that username was found.