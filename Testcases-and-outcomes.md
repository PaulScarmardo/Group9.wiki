## Test Cases for Login:
### test_login_view_loads_correctly
Input: A GET request to the 'login' view  
Expected Output: response status code = 200 & response template used = 'login.html'  
Produced Output: response status code = 200 & response template used = 'login.html'  
Test Result: **pass**
### test_login_buyer
Input: A POST request to 'login' view with login info of an existing buyer account  
Expected Output: response status code = 302 & response redirect = 'store'  
Produced Output: response status code = 302 & response redirect = 'store'  
Test Result: **pass**
### test_login_seller
Input: A POST request to 'login' view with login info of an existing seller account  
Expected Output: response status code = 302 & response redirect = 'sellerMenu'  
Produced Output: response status code = 302 & response redirect = 'sellerMenu'  
Test Result: **pass**
### test_login_wrong_password
Input: A POST request to 'login' view with a wrong password  
Expected Output: response status code = 200 & response contains the message 'Invalid !!'  
Produced Output: response status code = 200 & response contains the message 'Invalid !!'  
Test Result: **pass**
### test_logout
Input: A POST request to the 'logout' view  
Expected Output: session is cleared & response redirect = 'login'  
Produced Output: session is cleared & response redirect = 'login'  
Test Result: **pass**

## Test Cases for Buyer:

## Test Cases for Seller:
