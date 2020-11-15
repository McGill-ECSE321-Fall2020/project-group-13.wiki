
## Jump to:
| [User](https://github.com/McGill-ECSE321-Fall2020/project-group-13/wiki/RESTful-services-documentation#user)  | [Payment](https://github.com/McGill-ECSE321-Fall2020/project-group-13/wiki/RESTful-services-documentation#payment)  | [Order](https://github.com/McGill-ECSE321-Fall2020/project-group-13/wiki/RESTful-services-documentation#order)  | [Shipment](https://github.com/McGill-ECSE321-Fall2020/project-group-13/wiki/RESTful-services-documentation#shipment)  | [Address](https://github.com/McGill-ECSE321-Fall2020/project-group-13/wiki/RESTful-services-documentation#address)  | [Cart](https://github.com/McGill-ECSE321-Fall2020/project-group-13/wiki/RESTful-services-documentation#cart)  | [Artwork](https://github.com/McGill-ECSE321-Fall2020/project-group-13/wiki/RESTful-services-documentation#artwork)  |
# User
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /newuser  | Create a new user with the username and password given as parameters  | @RequestParam String username, @RequestParam String email, @RequestParam String password  | User |
| DELETE  | /user/{username}/delete  | Deletes the user whose username is given  | @PathVariable String username | **true** if the user was properly deleted. **false** otherwise|
| PUT  | /user/{username}/edit  | Edit user attributes based on parameters given  | @PathVariable String username, @RequestBody User user  |  User with updated attributes |
| GET  | /user/{username}/login  | Send authentication details to backend to login  | @PathVariable String username, @RequestParam String password  |  **if login successful**: User<br>**Else**: 500 error |
| GET  | /user/{username}/view| Send user details to be displayed on frontend  | @PathVariable String username  |  user|

# Payment
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /order/{orderId}/pay  | Create a new payment and link it to the order with id orderId  | @PathVariable int orderId, @RequestBody Payment payment  | Payment |
| GET  | /payments/gallery  | Calculate the commission made by the art gallery since the given date  | @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) java.util.Date date  | Commission made (USD) as a double |
| GET  | /payments/{user}/customer  |  Get the payments made by a user |@PathVariable String user | Set of payments made by user  |
| GET  | /payments/{artist}/artist  | Get the payments made to an artist  | @PathVariable String artist | Set of payments made to artist  |
| GET  | /payments/{id}  | Get a payment from a payment ID  | @PathVariable Integer id  | Payment |

# Order
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /user/{username}/new/order   | Create new order and link it to user. Fill order with artwork from user cart  | @PathVariable String username   | Order |
| PUT  | /order/{orderId}/delivery  | Set whether the order will be shipped or not  | @PathVariable int orderId, @RequestParam boolean delivery | updated Order |
| GET  | /user/{username}/orders  | Get list of all orders associated with user  | @PathVariable String username  | list of orders  |
| GET  | /user/{username}/orders/most-recent  | Get most recent order made by user  | @PathVariable String username  | Order |
| GET  | /user/{username}/order/{orderId}  | Get order with ID orderId  | @PathVariableInteger orderId, @PathVariable String username  | Order |
| DELETE  | /user/{username}/delete/order/{orderId}  | Delete order with ID orderId associated with user  | @PathVariable  String username, @PathVariable Integer orderId | _**String**_: _"Success!"_ if succeeds.  _"Cannot delete order: " + error_ if fails |

# Shipment
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /order/{id}/shipping  | Create a new shipment and link it to the order with id orderId  | @PathVariable int id, @RequestParam int address, @RequestBody Shipment shipment  | Shipment |
| GET  | /user/{username}/shipments  | Get all shipments linked to user  | @PathVariable String username  | Set of shipments  |
|  GET | /order/{id}/shipment  |  Get shipment of order | @PathVariable int id| Shipment  |

# Address
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /user/{username}/new/address   | Create a new address and link it to the user given  | @PathVariable String username, @RequestBody Address address  | Address |
| PUT  | /address/{addressId}/update  | Update the address whose ID is addressID with the given values  | @PathVariable Integer addressId, @RequestBody Address address  | updated Address |
| GET  |  /user/{username}/addresses | Get the addresses of user whose username is username | @PathVariable String username  | Set of addresses linked to user  |

# Cart
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| PUT  | /user/{username}/edit+/cart  | Add artwork to cart associated to user. Create a cart if user does not have one  | @PathVariable String username, @RequestParam Integer artid | Updated Cart |
| GET  | /user/{username}/cart/{cartId}  | Get cart associated to user with ID cartID  | @PathVariable Integer cartId, @PathVariable String username   | Cart |
| GET  | /user/{username}/cart   | Get cart of user  | @PathVariable String username  |  Cart |
| DELETE  | /user/{username}/delete/cart/{cartId}  | Delete cart with ID cartId associated with user  | @PathVariable String username, @PathVariable Integer cartId | _**String**_: _"Success!"_ if succeeds.  _"Cannot delete order: " + error_ if fails  |
| PUT  | /user/{username}/edit-/cart  | Remove artwork from cart  | @PathVariable String username, @RequestParam Integer artid | Updated Cart |

# Artwork
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /artwork/new  | Create a new artwork with the parameters given  | @RequestParam String title, @RequestParam String[] artist , @RequestParam double worth, @RequestParam String imageURL  | Artwork |
| GET  | artwork/byId/{artId}  | Get artwork with ID artId | @PathVariable Integer artId | Artwork |
| GET  | artwork/{artist}/all  | Get all artwork by artist | @PathVariable String artist | Set of Artwork |
| GET  | artwork/all | Get all artworks by all artists |  | Set of Artwork |
| GET  | artwork/onPremise  | Get all artwork currently on gallery premise |  | Set of Artwork |
| GET  | artwork/onPremise/available  | Get artwork currently on gallery premise on sale |  | Set of Artwork |
| GET  | artwork/byCategory/{category} | Get all artwork of category | @RequestParam String category | Set of Artwork |
| GET  | artwork/byTitle/{title} | Get all artwork with title | @RequestParam String title | Set of Artwork |
| DELETE  | artwork/{artId}/delete   |  Delete artwork with ID artId | @PathVariable Integer artId | boolean. **true** if successful. **false** otherwise |
| PUT  | /artwork/{id}/update  | Update artwork with ID id using the parameters given  | @PathVariable Integer id, @RequestParam String description, @RequestParam String title, @RequestParam String creationDate, @RequestParam String dimensions, @RequestParam String medium, @RequestParam String collection, @RequestParam String imageURL, @RequestParam boolean artworkSold, @RequestParam boolean OnPremise, @RequestParam double worth  |  updated Artwork |