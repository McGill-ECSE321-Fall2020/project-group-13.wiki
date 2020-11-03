# User
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /newuser  |   | @RequestParam(name = "username") String username, @RequestParam(name = "email") String email, @RequestParam(name = "password") String password  | UserDto  |
| DELETE  | /user/{username}/delete  |   | @PathVariable("username") String username | boolean  |
| PUT  | /user/{username}/edit  |   | @PathVariable("username") String username, @RequestBody User user  |  UserDto |

# Payment
| Request type  | Endpoints  | Method description  | Inputs  | Outputs  |
|---|---|---|---|---|
| POST  | /order/{orderId}/pay  |   | @PathVariable("orderId") int orderId, @RequestBody Payment payment  | PaymentDto  |
| GET  | /payments/gallery  |   | @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) java.util.Date date  | double  |
| GET  | /payments/{user}/customer  |   |@PathVariable("user") String username   | Set<PaymentDto>  |
| GET  | /payments/{artist}/artist  |   | @PathVariable("artist") String username  | Set<PaymentDto>  |
| GET  | /payments/{id}  |   | @PathVariable("id") Integer id  | PaymentDto  |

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