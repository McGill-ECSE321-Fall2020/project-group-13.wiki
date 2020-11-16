![](https://github.com/McGill-ECSE321-Fall2020/project-group-13/blob/master/image/Basic%20Sales%20Process.jpeg)

The graph above illustrates the functional components. Our system makes use of a layered architecture. Front end, backend, and persistence are our three main layers. The front end handles basic input validation and information display. The backend handles the business logic. The persistence stores the data. Our platform is Heroku, where the entire system is housed. The frontend is housed in a different app from the app holding persistence and backend. The user interacts with this system through a website or through an Android application. 
# Frontend
## Web frontend
This subsystem takes data from the backend through REST API and displays them using Vue.JS. It is comprised of different "pages", each of which makes use of reusable components such as a Navbar. 

## Android frontend
This subsystem takes data from the backend and displays them in a mobile platform. The internal working largely mirrors that of the web frontend, so we do not repeat the structure here. 
### Login Page

The login page allows users to enter their username or password and log into their profile.

If users don’t have a profile, there is a link to the CreateProfile page

### Home Page

The homepage contains the navigation which allows visitors to Sign In, and once they are signed in allows them to View Cart, View Orders, and Sign Out.

Below there is displayed a list of featured artworks (selected by the museum) alongside their price, picture and name. Each of these artworks can be clicked to navigate to the Artwork Details page.

Below, there’s a display of the possible artwork categories, from which we can navigate to a page that displays all artworks of a given category

### Create Account

Users can enter account details and create an account to use the website on this page

### Upload Artwork

Allows users to enter artwork details and upload an image of the artwork

### Edit Artwork

Allows users to change the details of an artwork or change the display image of the artwork

### Artwork Page

Displays details about a selected artwork and allows users to add artwork to cart if the artwork is available for purchase.

It also displays the artists involved in the creation of the artwork and allows users to navigate to their profiles.

### Public User Profile

Displays a user’s profile picture, username, biography, email and a list of artworks created by the user.

### View Cart Profile

Displays details about each artwork added to the cart and allows users to remove artworks from the cart. Also displays the subtotal of all the artworks, and provides button to allow users to navigate to checkout page

### Checkout Page
Allows the user to enter shipping and payment details for the payment

### Edit Profile
Displays account details of the logged-in user and allows user to change account details

# REST Controller 

Handles GET, PUST, PUT, DELETE requests from the frontend and calls the appropriate business service methods with the proper parameters

# Business Services

### Art Service 
Handles all requests related to art. Creates, edits, deletes and gets artwork by any given criteria 

### Cart Service 
Handles all requests related to the cart. Creates, edits, deletes and gets cart by any given criteria 

### Address Service 
Handles all requests related to address. Handles all requests related to the addresses. Creates, edits, deletes and gets addresses by any given criteria 

### Order Service 
Handles all requests related to order. Handles all requests related to the order. Creates, edits, deletes and gets orders by any given criteria 

### Payment Service 
Handles all requests related to payment. Handles all requests related to the payments. Creates, edits, deletes and gets payments by any given criteria 

### User Service 
Handles all requests related to the user. Handles all requests related to the user. Creates, edits, deletes and gets users by any given criteria 

### Shipping Service 
Handles all requests related to shipping. Handles all requests related to the shipments. Creates, edits, deletes and gets shipments by any given criteria 


# Persistence
The Persistence layer enables business services to communicate with the Heroku Postgres database and perform CRUD operations on the objects generated from the model. 
# Firebase: It is an external component. It handles the storage of the images uploaded into our system. The frontend hands the images directly to the firebase storage. When the storage process is completed, an image URL will be sent to the backend for storage. It can be considered part of persistence if we use a high level of abstraction. 
