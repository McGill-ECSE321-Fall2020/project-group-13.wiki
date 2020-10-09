![](https://scontent.xx.fbcdn.net/v/t1.15752-9/120996077_2842847886038913_4431704107223174975_n.png?_nc_cat=110&_nc_sid=58c789&_nc_ohc=AEs9C0agzlEAX-NSevq&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=6ab4bcfd7f814a3869d04002b54973e3&oe=5FA4417A)

# Domain Model
Our domain model contains seven classes and two enumerations. All classes are enclosed in a composition relationship with the main application class (not shown).
Key decisions: 
<li>To promote artworks on premise, we would query the system for a list of artworks satisfying an onPremise attribute, instead of having someone with adminsitrator priviledges choosing promoted artwork. This reduces complexity of the model. 
<li>We decide to make no distinction between customers and users. Everyone can see the profile of everyone else. The same user can buy artwork and sell artwork with the same account. This improves user experience. 
<li>The shopping cart is abstracted away to its own class. It allows us to persist the shopping cart with its associated total price more easily. 
<li> The system should contain shipment details and order status. 
<li> We decided to not have a separate class for artist profile because the the bio can be appropriately stored in the user account. 
<li> It is not necessary that a payment be associated with each order, since one can place an order when the payment information is not fully set up. 
<li> We will provide the artists to see a list of artworks he has sold, so each artwork sold is not deleted from the database. Instead, it is simply marked as sold through an artworkSold attribute, and we will not display them to the public. 