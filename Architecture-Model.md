![](https://github.com/McGill-ECSE321-Fall2020/project-group-13/blob/master/image/Basic%20Sales%20Process.jpeg)


# Frontend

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



