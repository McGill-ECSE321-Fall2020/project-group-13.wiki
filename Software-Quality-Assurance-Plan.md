# **Software Quality Assurance Plan**

**Objectives:**
In this document we have defined our targeted coverage criteria. This includes the unit testing of all our service level methods, our controller methods and all other testable parts of software.

**Testing Framework:**
In line with what was learned in class and tutorials, we are using the JUnit 5 framework to do our unit tests for each of our methods. 

**Test Coverage Criteria:**
In order to balance time efficiency with test completeness, we aimed for a line coverage of 70% and a method coverage of 95%. 

# **Unit Testing Plan**

_Service Class Testing_

In order to simplify testing and aid simultaneous work, we created a separate service class for each object in our domain model.

This simplified testing as we could easily test each service class separately using its associated test class. To ensure that we were testing only the service classes in these unit tests and not the underlying database functionality, we used the Mockito extension to simulate database stubs and return data from a fake repository.

We are following a white box testing, since generally the tests for each class are mostly written by the same people who are writing the service methods.

Plan: write at least one test for each public service method. In accordance with general testing philosophy, if the service merely calls a DAO layer method (previously tested), then the service itself is not tested. 

_User Service Tests_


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
   <td>
OK
   </td>
  </tr>
  <tr>
   <td>createUser
   </td>
   <td>With already existing username
   </td>
   <td>Throw RegistrationException
   </td>
   <td>
OK
   </td>
  </tr>
  <tr>
   <td>createUser
   </td>
   <td>With empty password
   </td>
   <td>Throw RegistrationException
   </td>
   <td>
OK
   </td>
  </tr>
  <tr>
   <td>createUser
   </td>
   <td>With invalid email
   </td>
   <td>Throw RegistrationException
   </td>
   <td>
OK
   </td>
  </tr>
  <tr>
   <td>createUser
   </td>
   <td>With no username
   </td>
   <td>Throw RegistrationExceptionT
   </td>
   <td>
OK
   </td>
  </tr>
  <tr>
   <td>deleteUser
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>getUserByUsername
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>editEmail
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>login
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>editBio
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>editProfilePictureUrl
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>createToken
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>generateRandomPassword
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


_Artwork Service Tests_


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
   <td>With Invalid artist
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>deleteArtwork
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>deleteArtworkById
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>getArtworkById
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>getArtworksOfArtist
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>editArtwork_{attribute}
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


_Payment Service Tests_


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
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>getPaymentsForArtist
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>getPayment
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


_Cart Service Tests_


<table>
  <tr>
   <td>Method Tested
   </td>
   <td>Condition
   </td>
   <td>Result
   </td>
   <td>Expected 
   </td>
   <td>Passed
   </td>
  </tr>
  <tr>
   <td>createCart
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>getCart
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>getCartFromUser
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>deleteCart
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>removeFromCart
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>addToCart
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>updateTotal
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


_Order Service Tests_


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
   <td>deleteOrder
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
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
   <td>With valid input
   </td>
   <td>Removes given artwork from order
   </td>
   <td>OK
   </td>
  </tr>
  <tr>
   <td>addToOrder
   </td>
   <td>With valid input
   </td>
   <td>Adds new artwork to order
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
   <td>updateTotal
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


_Address Service Tests_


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
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>createAddress
   </td>
   <td>With invalid user
   </td>
   <td>
   </td>
   <td>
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
   <td>
   </td>
   <td>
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
   <td>
   </td>
   <td>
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


_Shipment Service Tests_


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
   <td>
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
   <td>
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
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>getAddressOfShipment
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>getShipmentOfOrder
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>getShipmentsOfUser
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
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


_Controller Testing_

The controller tests test the functionality of the GET/POST/PUT/DELETE methods in the controller, and use the actual service class methods to interact with the database instead of using Mockito to stub tests

User Controller Tests

Artwork Controller Tests

Address Controller Tests

Cart Controller Tests

Order Controller Tests

Payment Controller Tests

Shipment Controller Tests

Other means of Quality assurance

Static QA

Code review -- Each segment of the code is reviewed asynchronously (the “modern” code review process as introduced in class). 
