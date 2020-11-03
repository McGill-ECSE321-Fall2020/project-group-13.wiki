# User
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /newuser  | Create a new user with the username and password given as parameters  | @RequestParam String username, @RequestParam String email, @RequestParam String password  | serialized User object |
| DELETE  | /user/{username}/delete  | Deletes the user whose username is given  | @PathVariable String username | **true** if the user was properly deleted. **false** otherwise|
| PUT  | /user/{username}/edit  | Edit user attributes based on parameters given  | @PathVariable String username, @RequestBody User user  |  serialized User object with updated attributes |

# Payment
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /order/{orderId}/pay  | Create a new payment and link it to the order with id orderId  | @PathVariable int orderId, @RequestBody Payment payment  | Serialized payment object |
| GET  | /payments/gallery  | Calculate the commission made by the art gallery since the given date  | @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) java.util.Date date  | Commission made (USD) double  |
| GET  | /payments/{user}/customer  |  Get the payments made by a user |@PathVariable String user | Set of payments made by user  |
| GET  | /payments/{artist}/artist  | Get the payments made to an artist  | @PathVariable String artist | Set of payments made to artist  |
| GET  | /payments/{id}  | Get a payment from a payment ID  | @PathVariable Integer id  | Serialized payment object corresponding to the id given|

# Order
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /user/{username}/new/order   |   | @PathVariable String username   | OrderDto  |
| PUT  | /order/{orderId}/delivery  |   | @PathVariable int orderId, @RequestParam boolean delivery | OrderDto  |
| GET  | /user/{username}/orders  |   | @PathVariable String username  | List<OrderDto>  |
| GET  | /user/{username}/orders/most-recent  |   | @PathVariable String username  | OrderDto  |
| GET  | /user/{username}/order/{orderId}  |   | @PathVariableInteger orderId, @PathVariable String username  | OrderDto  |
| DELETE  | /user/{username}/delete/order/{orderId}  |   | @PathVariable  String username, @PathVariable Integer orderId | String  |

# Shipment
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /order/{id}/shipping  | Create a new shipment and link it to the order with id orderId  | @PathVariable int id, @RequestParam int address, @RequestBody Shipment shipment  | Serialized shipment object |
| GET  | /user/{username}/shipments  | Get all shipments linked to user  | @PathVariable String username  | List of shipments  |
|  GET | /order/{id}/shipment  |  Get shipment of order | @PathVariable int id| Serialized shipment object  |

# Address
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /user/{username}/new/address   |   | @PathVariable String username, @RequestBody Address address  | AddressDto  |
| PUT  | /address/{addressId}/update  |   | @PathVariable Integer addressId, @RequestBody Address address  | AddressDto  |
| GET  |  /user/{username}/addresses |   | @PathVariable String username  | Set<AddressDto>  |

# Cart
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| PUT  | /user/{username}/edit+/cart  |   | @PathVariable String username, @RequestParam Integer artid| CartDto  |
| GET  | /user/{username}/cart/{cartId}  |   | @PathVariable Integer cartId, @PathVariable String username   | CartDto  |
| GET  | /user/{username}/cart   |   | @PathVariable String username  |  CartDto |
| DELETE  | /user/{username}/delete/cart/{cartId}  |   | @PathVariable String username, @PathVariable Integer cartId | String  |
| PUT  | /user/{username}/edit-/cart  |   | @PathVariable String username, @RequestParam Integer artid | CartDto  |

# Artwork
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /artwork/new  |   | @RequestParam String title, @RequestParam String[] artist , @RequestParam double worth  | ArtworkDto  |
| GET  | artwork/{artId}  |   | @PathVariable Integer artId | ArtworkDto  |
| DELETE  | artwork/{artId}/delete   |   | @PathVariable Integer artId | boolean  |
| PUT  | /artwork/{id}/update  |   | @PathVariable Integer id, @RequestParam(name="description", required=false  |  ArtworkDto |