# User
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /newuser  | Create a new user with the username and password given as parameters  | @RequestParam String username, @RequestParam String email, @RequestParam String password  | serialized User object |
| DELETE  | /user/{username}/delete  | Deletes the user whose username is given  | @PathVariable String username | **true** if the user was properly deleted. **false** otherwise|
| PUT  | /user/{username}/edit  | Edit user attributes based on parameters given  | @PathVariable String username, @RequestBody User user  |  serialized User object with updated attributes |

# Payment
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /order/{orderId}/pay  | Create a new payment and link it to the order with id orderId  | @PathVariable("orderId") int orderId, @RequestBody Payment payment  | Serialized payment object |
| GET  | /payments/gallery  | Calculate the commission made by the art gallery since the given date  | @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) java.util.Date date  | Commission made (USD) double  |
| GET  | /payments/{user}/customer  |  Get the payments made by a user |@PathVariable("user") String username   | Set of payments made by user  |
| GET  | /payments/{artist}/artist  | Get the payments made to an artist  | @PathVariable("artist") String username  | Set of payments made to artist  |
| GET  | /payments/{id}  | Get a payment from a payment ID  | @PathVariable("id") Integer id  | Serialized payment object corresponding to the id given|

# Order
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /user/{username}/new/order   |   | @PathVariable String username   | OrderDto  |
| PUT  | /order/{orderId}/delivery  |   | @PathVariable int orderId, @RequestParam(name = "delivery") boolean isDelivery  | OrderDto  |
| GET  | /user/{username}/orders  |   | @PathVariable String username  | List<OrderDto>  |
| GET  | /user/{username}/orders/most-recent  |   | @PathVariable String username  | OrderDto  |
| GET  | /user/{username}/order/{orderId}  |   | @PathVariable("orderId") Integer id, @PathVariable("username") String username  | OrderDto  |
| DELETE  | /user/{username}/delete/order/{orderId}  |   | @PathVariable("username") String username, @PathVariable("orderId") Integer id  | String  |

# Shipment
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /order/{id}/shipping  |   | @PathVariable("id") int orderId, @RequestParam(name="address") int addressId, @RequestBody Shipment shipment  | ShipmentDto  |
| GET  | /user/{username}/shipments  |   | @PathVariable String username  | Set<ShipmentDto>  |
|   |   |   |   |   |

# Address
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /user/{username}/new/address   |   | @PathVariable("username") String username, @RequestBody Address address  | AddressDto  |
| PUT  | /address/{addressId}/update  |   | @PathVariable(name = "addressId") Integer addressId, @RequestBody Address address  | AddressDto  |
| GET  |  /user/{username}/addresses |   | @PathVariable String username  | Set<AddressDto>  |

# Cart
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| PUT  | /user/{username}/edit+/cart  |   | @PathVariable("username") String username, @RequestParam(name="artid") Integer artId  | CartDto  |
| GET  | /user/{username}/cart/{cartId}  |   | @PathVariable("cartId") Integer id, @PathVariable("username") String username   | CartDto  |
| GET  | /user/{username}/cart   |   | @PathVariable String username  |  CartDto |
| DELETE  | /user/{username}/delete/cart/{cartId}  |   | @PathVariable("username") String username, @PathVariable("cartId") Integer id  | String  |
| PUT  | /user/{username}/edit-/cart  |   | @PathVariable("username") String username, @RequestParam(name="artid") Integer artId  | CartDto  |

# Artwork
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /artwork/new  |   | @RequestParam(name="artid") String title, @RequestParam(name="artist") String[] artists , @RequestParam(name="worth") double worth  | ArtworkDto  |
| GET  | artwork/{artId}  |   | @PathVariable("artId") Integer id  | ArtworkDto  |
| DELETE  | artwork/{artId}/delete   |   | @PathVariable("artId") Integer id  | boolean  |
| PUT  | /artwork/{id}/update  |   | @PathVariable("id") Integer artId, @RequestParam(name="description", required=false  |  ArtworkDto |