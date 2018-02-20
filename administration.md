* Reference: https://iiif.library.utoronto.ca/presentation/v2/#!/Administration/RegisterPostAdmin

* The API supports two levels of User management. 
 * Admin User
 * Staff User

## Admin Users
* Admin users have full access to perform any authenticated requests on any objects in the database. These include `POST`, `PUT` and `DELETE`. 
* In order to create a new admin user, a `POST` request must be sent to `/auth/admin` along with the required params in the body (`username`, `email`, `password` and `secretKey`). The value for the `secretKey` is defined in the API settings and must be kept secret from public view. 
* Apart from performing actions on objects, admin users can create/update/delete accounts for `Staff` users.

## Staff Users
* Staff users have full access to perform any authenticated requests on any objects that they own. This is identified by the internal property `ownedBy` in an object. A newly created object will have the staff user who sent the request as the owner. Additional `PUT` and `DELETE` requests on that object can only be performed by that staff user.

## FAQ
* How to share an object with multiple staff users ?
 * An admin user can update the object which multiple staff users wants to share by performing a `PUT` for that object and updating the `ownedBy` internal field. The `ownedBy` is a list of staff `usernames` who have authenticated access to that object. 

* How to block access to an object from all staff users ?
 * An admin user can update the `ownedBy` field to be an empty list. This will make the object editable only by an admin user. 