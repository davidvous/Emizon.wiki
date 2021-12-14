# Users
### Sign Up Functionality
**User Story**
- [ ] As a User, I want to be able to sign up for the website so I can use the website. 
  - When I am on the sign-up page:
     - [ ] I would like to be able to enter my email, username, password, and confirmed password on a sign-up form.
     - [ ] After successfully signing up, I would like the site to log me in automatically.
- [ ] As a User, when I enter invalid data on the sign-up form:
  - [ ] I would like the website to inform me of validations that I failed.
 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation bar for Sign Up (only when not already logged in).
- [ ] When clicking the link/button the user is redirected to a sign-up form.
- [ ] After filling out the form and clicking a Submit button, an account is created.
- [ ] The user is redirected to their cart page or the products page.
- [ ] The user can visually identify they’ve been logged in/signed up by having their username displayed in the navigation bar. 
***

### Login Functionality
**User Story**
- [ ] As a User, I want to log in with my previously created account so I can use the website. 
- [ ] As a User, when I enter invalid data on the log-in form:
  - [ ] I would like the website to inform me of validations that I failed.

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for login (only when not already logged in).
- [ ] When clicking the link/button the user is redirected to a login form.
- [ ] After filling out the form with username and password and clicking a Login button, the user is logged in.  
- [ ] The user is redirected to the user's cart page or the products page.
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 
***

### Logout Functionality
**User Story**
- [ ] As a Logged In User, I can log out of my account so I can ensure it is not used without my permission. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in).
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages, the user does not appear to be logged in.
- [ ] The logged-out user can log in with a separate account without issue. 
- [ ] The logged-out user gets redirected to the main products page.
***

### Demo User Functionality
**User Story**
- [ ] As a User, I can use a Demo Account so that I can quickly see the features the app provides me without having to register.

**Acceptance Criteria**
- [ ] A link/button appears in the navigation bar titled “Demo Login”  (only when logged out).
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (previously created for showing off the app) without the need to fill out the signup/login form. 
- [ ] The user is redirected if they successfully loggd
***
# Shopping Cart
### 1. Create Shopping Cart
**User Story**
- [ ] As a logged-in user, I want to be able to create a shopping cart

**Acceptance Criteria**
- [ ] When I’m on the product detail page, I would like to be able to enter a quantity and add those item(s) to my shopping cart
***

### 2. Read Shopping Cart
**User Story**
- [ ] As a logged-in user, I want to be able to click on the shopping cart icon in the navigation bar and view the details

**Acceptance Criteria**
- [ ] There is a pane in the sidebar that I can click to directly view all the items I currently have in my shopping cart.
***

### 3. Update Shopping Cart
**User Story**
- [ ] As a logged-in user, I want to be able to edit the items that are in my shopping cart.

**Acceptance Criteria**
- [ ] When viewing the items in my shopping cart, I would like to be able to edit the quantity of items in my shopping cart
***

### 4. Delete Shopping Cart
**User Story**
- [ ] As a logged-in User, I want to be able to delete items from my shopping cart

**Acceptance Criteria**
- [ ] When viewing the items in my shopping cart, there should be a button that allows me to delete the item(s) in my shopping cart

***

# Product Review Functionality
### 1. Create Product Review
**User Story**
- [ ] As a logged-in User, I want to be able to create a review for a specific product.

**Acceptance Criteria**
- [ ] When I am on a specific product page, I want to be able to write a review from a field at the bottom of the product page.
***

### 2. Read Product Review
**User Story**
- [ ] As a logged-in User, I want to be able to view reviews for a specific product if it exists.

**Acceptance Criteria**
- [ ] When I am on a specific product page, I can view all reviews for that specific product if they exist.
***

### 3. Update Product Review
**User Story**
- [ ] As a logged-in User, I want to be able to edit my own review for a specific product if it exists.

**Acceptance Criteria**
- [ ] When I am on a specific product page, if my review exists for that specific product, there will be an edit button I can click to edit it.
***

### 4. Delete Product Review
**User Story**
- [ ] As a Logged-in User, I want to be able to delete my own review for a specific product if it exists.

**Acceptance Criteria**
- [ ] When I am on a specific product page, if my review exists for that specific product, there will be a delete button I can click to delete it.
***

# Product Review Ratings Functionality
### 1. Create Product Rating
**User Story**
- [ ] As a logged-in User, I want to be able to create a product review rating for a specific product.
***

### 2. Read Product Rating
**User Story**
- [ ] As a logged-in User, I want to be able to view product ratings for a specific product if it exists.

**Acceptance Criteria**
- [ ] When I am on a specific product page, I can view all product ratings for that specific product if they exist.
***

### 3. Update Product Rating
**User Story**
- [ ] As a logged-in User, I want to be able to edit my own product rating for a specific product if it exists.

**Acceptance Criteria**
- [ ] When I am on a specific product page, if my product rating exists for that specific product, there will be an edit button I can click to edit it.
***

# Product Orders
### 1. Create Order
**User Story**
- [ ] As a logged-in User, I want to be able to create an order utilizing my shopping cart.

**Acceptance Criteria**
- [ ] When I am at the checkout page and confirming my order, I would like to be able to enter a shipping address and payment information to place my order

### 2. Read Order
**User Story**
- [ ] As a logged-in User, I want to be able to click on a specific order and see the details.

**Acceptance Criteria**
- [ ] When I am on the specific user's orders' page, I would like to be able to view the details of the order
***