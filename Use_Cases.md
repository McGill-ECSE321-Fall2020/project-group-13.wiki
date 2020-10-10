# Diagram


The following is a use case diagram with selected use cases. (view below for detailed use case)

<img width="700" alt="image" src="https://user-images.githubusercontent.com/52505145/95644516-2b668800-0a85-11eb-9b18-b2fdf7029c38.png">


# Detailed Use Cases
### Place artwork order

**Scenario:** A customer is attempting to place an order for artwork

- Actors: Customer (hereafter referred to as User), OAMS
- Intention: The intention of the customer user is to purchase an artwork he likes featured on the site.

**Pre-conditions**

1. User has already created an account

**Main Flow**

User selects delivery option and there is no address or registration information associated with User Profile

1. User fills cart with desired artwork
2. User enters payment information
3. User selects delivery option
4. User enters delivery address
5. User confirms order

**Alternative Flows**

User selects pickup option and there is no address or registration information associated with User Profile

1. User fills cart with desired artwork
2. User enters payment information
3. User confirms order

User selects either delivery/pickup option and there is address or registration information associated with User Profile

1. User fills cart with desired artwork
2. User confirms order

Payment information invalid

1. User enters payment info
2. Payment information invalid, user directed to step 2

Postcondition (success): The order is successfully placed

Postcondition (failure): The order is not successfully placed

--------------------------------------------

### Create Account

**Scenario:** The user is attempting to create an account

Pre-conditions: None

**Mainflow**

1. The user enters their email address
2. The user enters their username
3. The user enters their password
4. The user re-enters their password
5. The user uploads their profile picture
6. The user clicks the create account button

**Alternate Flows**

Email address already associated with account

1. The user enters their email address
2. The email address is already associated with an account
3. The user is directed to the login page

Username already exists

1. The user enters their username
2. The username already exists, user directed to step 2 to choose another username

Password invalid

1. The user enters their password
2. The password is invalid/too weak
3. The user is directed to step 3 to enter their password

Password don&#39;t match

1. The user re-enters their password
2. The passwords don&#39;t match, thus the user is directed to step 4

Post-condition: A new account is created for the user

Pre-condition: No new account is create for the user

----------------------------------------------------

### Search Marketplace

**Scenario:** The user is attempting to search the marketplace database by entering a search term and filtering the results by artwork characteristics

**Pre-condition** :

1. The user has an account
2. The online at marketplace database contains artworks

**Mainflow**

Successful search

1. The user enters the search term
2. The user sets the artwork characteristics to filter/order results by
3. The user clicks the search button
4. The art marketplace returns a list of artworks that match the users query for the user to view

**Alternate Flows**

No matching artwork

1. The user clicks the search button
2. There are no matching entries in the database and no artworks are returned for the user to view
3. The user is prompted to make another query with different search criteria

Database error

1. The user clicks the search button
2. There is a database error and no artworks are returned for the user to view
3. The user is prompted to search the database again at a later time

**Post condition (success):** A page containing the results of the customer&#39;s query is displayed to the user

**Post condition (failure):** The search fails and no search results are displayed to the user

----------------------------------------------------

### Promote artwork

**Scenario:** The art gallery administrator wants to promote selected artworks on the main page of the website

**Pre-condition:**

1. There exist on premises artworks in the art marketplace database

**Main flow**

Manual selection of promoted artworks

1. The admin selects the manual option of promotion
2. The admin selects artwork to be promoted
3. The system checks selected artworks to ensure they are available on premises
4. Selected artworks are displayed on a banner near the top of the art marketplace

**Alternate flows**

Automatic selection of promoted artworks

1. The admin selects the automatic option of promotion
2. The system randomly selects artworks to be promoted
3. Selected artworks are displayed on a banner near the top of the art marketplace

**Post condition (success):** On premises artworks are displayed prominently to users visiting the online marketplace

--------------------------------------------------

### Edit Artwork

**Scenario:** As an artist, I want to edit the information of my artworks on the online marketplace so that the customers can see the latest information

**Main success scenario**

1. The artist logs into his user account
2. The artist selects the artwork he wants to modify
3. The artist chooses the type of information he would like to modify
4. The artist inputs the updated information
5. The artist saves the information
6. The online marketplace updates the database queried by customers

**Alternate scenarios**

2.a. The artist chooses to register a new artwork

* 2.a.1. The artist enters all the information about the artwork

* 2.a.2. The artist saves the information

* 2.a.3. The online marketplace creates a new artwork that can be queried by customers

2.b The artist chooses to remove an artwork

* 2.b.1. The artist confirms removing the artwork

* 2.b.2. The online marketplace deletes the artwork from the database

4.a The artist inputs invalid information

* 4.a.1. Repeat step 4

4.b. The artist cancels the edit process

* 4.b.1 The database is unchanged

6.a The online marketplace could not update the database successfully

* 6.a.1 The artist sees an error message.

--------------------------------------------------

### Login to User Account

**Scenario:** As a user, I want to login to my account so that I can access the viewing system and my portal. 

**Main success scenario**

1. The user enters the username and password on a login page
2. The user sends the information to the system to verify credentials.
3. The user is directed to the portal.

**Alternate scenarios**

1.a. The user enters an incorrect password

* 2.a.1. The system shows an error.

* 2.a.2. Step 1 is repeated.

* 2.a.3. The online marketplace creates a new artwork that can be queried by customers

1.b The user chooses the "Forget password" option on the login page

* 1.b.1. The system sends an email to the email address registered with the username

    - 1.b.1a The user clicks on the link contained by the email within 30 minutes
       * The user enters a new password
       * Step 1 is repeated
    - 1.b.1b The user fails to clicks on the link contained by the email within 30 minutes
       * Step 1 is repeated
