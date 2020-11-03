# **Software Quality Assurance Plan**

**Objectives:**
In this document we have defined our targeted coverage criteria. This includes the unit testing of all our service level methods, our controller methods and all other testable parts of software.

**Testing Framework:**
In line with what was learned in class and tutorials, we are using the JUnit 5 framework to do our unit tests for each of our methods. 

**Test Coverage Criteria:**
In order to balance time efficiency with test completeness, we aimed for a line coverage of 85% and a method coverage of 95%. 

**Static QA:**
Our team follows a mix of traditional and modern code review process. Two members are in the Unit Test and Service team. Two other members are in the Controller methods and REST API team. After one member finishes working his share of code, he pushes the code to Github, and the code is reviewed by the other member in charge of that part of the code. The feedbacks are relayed to the author by a meeting. 

**Unit Test Result summary:**
Our team meets the test coverage goal. The line coverage for the Services is at 91%. The method coverage for the Services is greater than 98%. 
# **Unit Testing Plan**

_Class Testing_

In order to simplify testing and aid simultaneous work, we created a separate service class for each object in our domain model.

This simplified testing as we could easily test each service class separately using its associated test class. To ensure that we were testing only the service classes in these unit tests and not the underlying database functionality, we used the Mockito extension to simulate database stubs and return data from a fake repository.

We are following a white box testing, since generally the tests for each class are mostly written by the same people who are writing the service methods.

We plan to write at least one test for each public service method. In accordance with general testing philosophy, if the service merely calls a DAO layer method (previously tested), **then the service itself is not tested.** 

_User Tests - 88% Coverage_

<table>
  <tr>
   <td>Method Tested
   </td>
   <td>Condition
   </td>
   <td>Expected 
   </td>
   <td>Passed
   </td>
  </tr>
  <tr>
   <td>createUser
   </td>
   <td>With valid input
   </td>
   <td>User created
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createUser
   </td>
   <td>With already existing username
   </td>
   <td>Throw RegistrationException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createUser
   </td>
   <td>With empty password
   </td>
   <td>Throw RegistrationException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createUser
   </td>
   <td>With invalid email
   </td>
   <td>Throw RegistrationException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createUser
   </td>
   <td>With no username
   </td>
   <td>Throw RegistrationException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createUser
   </td>
   <td>With empty password
   </td>
   <td>Throw RegistrationException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>deleteUser
   </td>
   <td>With valid parameters
   </td>
   <td>Selected user deleted
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>deleteUser
   </td>
   <td>With null user
   </td>
   <td>Throw exception
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getUserByUsername
   </td>
   <td>With valid parameters 
   </td>
   <td>Returns user with given username
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getUserByUsername
   </td>
   <td>With null username
   </td>
   <td>Throws exception
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editEmail
   </td>
   <td>With valid parameters
   </td>
   <td>Email successfully edited
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>login
   </td>
   <td>With valid inputs
   </td>
   <td>Successful login
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>login
   </td>
   <td>With invalid password 
   </td>
   <td>Unsuccessful login, throws exception
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>resetPassword
   </td>
   <td>With valid parameters 
   </td>
   <td>Password reset
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>resetPassword
   </td>
   <td>With invalid user
   </td>
   <td>Nothing changed, throws exception
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editBio
   </td>
   <td>With valid parameters
   </td>
   <td>Bio changed 
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editBio
   </td>
   <td>With null user
   </td>
   <td>Throws exception
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editProfilePictureUrl
   </td>
   <td>With valid input
   </td>
   <td>Url changed 
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editEmail
   </td>
   <td>With valid email
   </td>
   <td>Email changed 
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editEmail
   </td>
   <td>WIth invalid email
   </td>
   <td>Throw Exception
   </td>
   <td>OK
   </td>
  </tr>
</table>


_Artwork Tests - 97% Coverage_


<table>
  <tr>
   <td>Method Tested
   </td>
   <td>Condition
   </td>
   <td>Expected
   </td>
   <td>Passed
   </td>
  </tr>
  <tr>
   <td>createArtwork
   </td>
   <td>Valid artwork
   </td>
   <td>Creates new artwork
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createArtwork
   </td>
   <td>With zero worth
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createArtwork
   </td>
   <td>With invalid artist
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createArtwork
   </td>
   <td>With invalid artist name
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>deleteArtwork
   </td>
   <td>With valid parameters
   </td>
   <td>Deletes selected artwork
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getArtworkById
   </td>
   <td>With valid ID
   </td>
   <td>Returns artwork
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getArtworksOfArtist
   </td>
   <td>With valid artist
   </td>
   <td>Return set of artworks of an artist
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editArtwork_dimension
   </td>
   <td>Valid dimensions
   </td>
   <td>Dimensions successfully changed
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editArtwork_date
   </td>
   <td>Valid date
   </td>
   <td>Date successfully changed
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editArtwork_collection
   </td>
   <td>Valid collection
   </td>
   <td>Collection successfully changed 
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editArtwork_title
   </td>
   <td>Valid title string 
   </td>
   <td>Title successfully changed
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editArtwork_worth
   </td>
   <td>Valid worth double
   </td>
   <td>Worth successfully changed
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editArtwork_isOnPremise
   </td>
   <td>Valid boolean
   </td>
   <td>isOnPremise boolean successfully changed
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editArtwork_medium
   </td>
   <td>Valid string
   </td>
   <td>Medium successfully changed
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editArtwork_isSold
   </td>
   <td>Valid boolean
   </td>
   <td>isSold boolean changed
   </td>
   <td>OK
   </td>
  </tr>
</table>


_Payment Tests - 87.7% Coverage_


<table>
  <tr>
   <td>Method Tested
   </td>
   <td>Condition
   </td>
   <td>Result
   </td>
   <td>Passed
   </td>
  </tr>
  <tr>
   <td>createPayment
   </td>
   <td>Valid input
   </td>
   <td>Creates payment
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createPayment
   </td>
   <td>With invalid order
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createPayment
   </td>
   <td>With invalid card number
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createPayment
   </td>
   <td>With expired card
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>calculateGalleryCommissionAfter
   </td>
   <td>With valid input
   </td>
   <td>Calculate correct gallery commision
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getPaymentsForCustomer
   </td>
   <td>With valid inputs
   </td>
   <td>Get payments associated to given customer
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getPaymentsForArtist
   </td>
   <td>With valid inputs
   </td>
   <td>Get payments associated to given artist
   </td>
   <td>OK
   </td>
  </tr>
</table>


_Cart Service Tests - 94% Coverage_


<table>
  <tr>
   <td>Method Tested
   </td>
   <td>Condition
   </td>
   <td>Expected 
   </td>
   <td>Passed
   </td>
  </tr>
  <tr>
   <td>createCart
   </td>
   <td>With single valid artwork
   </td>
   <td>Cart initialized containing one artwork
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createCart
   </td>
   <td>With single invalid artwork
   </td>
   <td>Throw Exception
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createCart 
   </td>
   <td>With null artwork
   </td>
   <td>Throw Exception
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createCart
   </td>
   <td>With null user, set of artwork
   </td>
   <td>Throw Exception
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createCart
   </td>
   <td>With valid user, ser of artwork
   </td>
   <td>Cart initialized with set of artwork
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createCart
   </td>
   <td>With null user
   </td>
   <td>Throw Exception
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getCart
   </td>
   <td>With valid ID
   </td>
   <td>Return cart
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getCartFromUser
   </td>
   <td>With valid parameters
   </td>
   <td>Get cart of user
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getCartFromUser
   </td>
   <td>With invalid user
   </td>
   <td>Throw Exception
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>deleteCart
   </td>
   <td>With valid parameters
   </td>
   <td>Delete cart 
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>removeFromCart
   </td>
   <td>Remove single artwork
   </td>
   <td>Removes artwork from cart
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>removeFromCart
   </td>
   <td>Remove set of artwork
   </td>
   <td>Removes set of artwork from cart
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>removeFromCart
   </td>
   <td>With null artwork
   </td>
   <td>Throw Exception
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>removeFromCart
   </td>
   <td>With null cart
   </td>
   <td>Throw Exception
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>addToCart
   </td>
   <td>Multiple valid artworks 
   </td>
   <td>Artworks added to cart
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>addToCart
   </td>
   <td>Multiple artworks, invalid user
   </td>
   <td>Throw exception
   </td>
   <td>OK
   </td>
  </tr>
</table>


_Order Tests - 86% Coverage_


<table>
  <tr>
   <td>Method Tested
   </td>
   <td>Condition
   </td>
   <td>Result
   </td>
   <td>Passed
   </td>
  </tr>
  <tr>
   <td>createOrder
   </td>
   <td>With valid input, no artworks
   </td>
   <td>Creates empty order
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createOrder
   </td>
   <td>With valid input, some artworks
   </td>
   <td>Creates order with artworks
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createOrder 
   </td>
   <td>With null user, single artwork
   </td>
   <td>Throws IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createOrder
   </td>
   <td>With null user, set of artwork
   </td>
   <td>Throws IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getOrder
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>getOrdersFromUser
   </td>
   <td>With valid input
   </td>
   <td>Returns list of order from user
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getOrdersFromUser 
   </td>
   <td>With null user 
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getMostRecentOrder
   </td>
   <td>With valid input
   </td>
   <td>Get most recent order
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getMostRecentOrder
   </td>
   <td>With null user
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>deleteOrder
   </td>
   <td>With valid parameters
   </td>
   <td>Deletes the selected order
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>deleteOrder
   </td>
   <td>With null order delete
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>removeFromOrder
   </td>
   <td>With single artwork
   </td>
   <td>Removes given artwork from order
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>removeFromOrder
   </td>
   <td>With set of artworks
   </td>
   <td>Removes given set of artworks from order
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>removeFromOrder
   </td>
   <td>With null order
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>addToOrder
   </td>
   <td>With single artwork
   </td>
   <td>Adds new artwork to order
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>addToOrder
   </td>
   <td>With set of artworks
   </td>
   <td>Adds set of artworks to order
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>addPaymentToOrder
   </td>
   <td>With valid input
   </td>
   <td>Adds payment to order
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>addShipmentToOrder
   </td>
   <td>With valid order
   </td>
   <td>Adds shipment to order
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editIsDelivery
   </td>
   <td>With valid parameters
   </td>
   <td>Edits isDelivery attribute
   </td>
   <td>OK
   </td>
  </tr>
</table>


_Address Tests - 96% Coverage_


<table>
  <tr>
   <td>Method Tested
   </td>
   <td>Condition
   </td>
   <td>Expected 
   </td>
   <td>Passed
   </td>
  </tr>
  <tr>
   <td>createAddress
   </td>
   <td>With valid input
   </td>
   <td>Address created
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createAddress
   </td>
   <td>With invalid user
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createAddress
   </td>
   <td>With missing arguments
   </td>
   <td>Throw InvalidArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getAddressesByUser
   </td>
   <td>Valid Input
   </td>
   <td>Return addresses of user
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getAddressesByUser
   </td>
   <td>With null input
   </td>
   <td>Throw InvalidArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getUserOfAddress
   </td>
   <td>With valid input
   </td>
   <td>Return user of address
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getUserOfAddress
   </td>
   <td>With null user
   </td>
   <td>Throw InvalidArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getAddressById
   </td>
   <td>With valid input
   </td>
   <td>Address with inputted ID returned 
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getAddressByAddressID
   </td>
   <td>With invalid input
   </td>
   <td>Throw InvalidArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>deleteAddress
   </td>
   <td>With valid input
   </td>
   <td>Removes address from repository
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>updateAddress
   </td>
   <td>With valid input
   </td>
   <td>Updates address information
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>updateAddress
   </td>
   <td>Updating non existent address
   </td>
   <td>Throw Illegal Argument Exception
   </td>
   <td>OK
   </td>
  </tr>
</table>


_Shipment Tests - 92% Coverage_


<table>
  <tr>
   <td>Method Tested
   </td>
   <td>Condition
   </td>
   <td>Expected 
   </td>
   <td>Passed
   </td>
  </tr>
  <tr>
   <td>createShipment
   </td>
   <td>With valid input
   </td>
   <td>Create object
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createShipment
   </td>
   <td>With order null
   </td>
   <td>Throw illegal argument exception
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createShipment
   </td>
   <td>With address invalid
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createShipment 
   </td>
   <td>With date null
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>createShipment
   </td>
   <td>With time null
   </td>
   <td>Throw illegal argument exception
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getShipment
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>getUserOfShipment
   </td>
   <td>With valid parameters 
   </td>
   <td>Returns user of shipment
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getAddressOfShipment
   </td>
   <td>With valid parameters
   </td>
   <td>Returns the address of given shipment
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getShipmentOfOrder
   </td>
   <td>With valid parameters
   </td>
   <td>Returns the shipment of given order
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getShipmentOfOrder
   </td>
   <td>With invalid order
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getShipmentsOfUser
   </td>
   <td>With invalid user 
   </td>
   <td>Throw IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>getAllShipments
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>editShipmentStatus
   </td>
   <td>Valid input
   </td>
   <td>Changed status
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editShipmentStatus
   </td>
   <td>Null input
   </td>
   <td>IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editShipmentEstimatedDate
   </td>
   <td>Valid input
   </td>
   <td>Changed date
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editShipementEstimatedDate
   </td>
   <td>Null input
   </td>
   <td>IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editShipmentEstimatedTime
   </td>
   <td>Valid input
   </td>
   <td>Changed time
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>editShipmentEstimatedTime
   </td>
   <td>Null input
   </td>
   <td>IllegalArgumentException
   </td>
   <td>OK
   </td>
  </tr>
</table> 
