## Place artwork order

*Scenario*: A customer is attempting to place an order for artwork

### Pre-conditions
User has already created an account

### Main Flow

Delivery, no payment info, no address info 
1. User fills cart with desired artwork
2. User enters payment information
3. User selects delivery option
4. User enters delivery address
5. User confirms order

### Alternative Flows

Pick up, no payment info, no address info
User fills cart with desired artwork
User enters payment information
User confirms order

Delivery, payment info, address available
User fills cart with desired artwork
User confirms order

Payment information invalid
User enters payment info
Payment information invalid, user directed to step 2

Postcondition (success): The order is successfully placed
Postcondition (failure): The order is not successfully placed

---------------------
Create Account

Scenario: The user is attempting to create an account

Pre-conditions: None

Mainflow 
The user enters their email address
The user enters their username
The user enters their password
The user re-enters their password
The user uploads their profile picture
The user clicks the create account button

Alternate Flows

Email address already associated with account
The user enters their email address
The email address is already associated with an account
The user is directed to the login page

Username already exists 
The user enters their username
The username already exists, user directed to step 2 to choose another username 

Password invalid
The user enters their password
The password is invalid/too weak
The user is directed to step 3 to enter their password 

Password don’t match
The user re-enters their password
The passwords don’t match, thus the user is directed to step 4

Post-condition: A new account is created for the user
Pre-condition: No new account is create for the user

-------------
Search Marketplace

Scenario: The user is attempting to search the marketplace database by entering a search term and filtering the results by artwork characteristics

Pre-condition: 
The user has an account
The online at marketplace database contains artworks

Mainflow

Successful search
The user enters the search term
The user sets the artwork characteristics to filter/order results by
The user clicks the search button
The art marketplace returns a list of artworks that match the users query for the user to view

Alternate Flows

No matching artwork
The user clicks the search button
There are no matching entries in the database and no artworks are returned for the user to view
The user is prompted to make another query with different search criteria

Database error
The user clicks the search button
There is a database error and no artworks are returned for the user to view
The user is prompted to search the database again at a later time


Post condition (success): A page containing the results of the customer’s query is displayed to the user
Post condition (failure): The search fails and no search results are displayed to the user

------------------------
Promote artwork

Scenario: The art gallery administrator wants to promote selected artworks on the main page of the website

Pre-condition:
There exist on premises artworks in the art marketplace database

Main flow

Manual selection of promoted artworks
The admin selects the manual option of promotion
The admin selects artwork to be promoted
The system checks selected artworks to ensure they are available on premises
Selected artworks are displayed on a banner near the top of the art marketplace

Alternate flows

Automatic selection of promoted artworks

The admin selects the automatic option of promotion
The system randomly selects artworks to be promoted 
Selected artworks are displayed on a banner near the top of the art marketplace

Post condition (success): On premises artworks are displayed prominently to users visiting the online marketplace
------------------------

Edit Artwork

Scenario: As an artist, I want to edit the information of my artworks on the online marketplace so that the customers can see the latest information

Main success scenario
The artist logs into his user account
The artist selects the artwork he wants to modify
The artist chooses the type of information he would like to modify
The artist inputs the updated information
The artist saves the information
The online marketplace updates the database queried by customers
Alternate scenarios
2.a. The artist chooses to register a new artwork
	2.a.1. The artist enters all the information about the artwork
	2.a.2. The artist saves the information
	2.a.3. The online marketplace creates a new artwork that can be queried by customers
2.b The artist chooses to remove an artwork
	2.a.1. The artist confirms removing the artwork
	2.a.2. The online marketplace deletes the artwork from the database
4.a The artist inputs invalid information
	4.a.1. Repeat step 4
4.b. The artist cancels the edit process
	4.b.1 The database is unchanged
6.a The online marketplace could not update the database successfully
	6.a.1 The artist sees an error message.




