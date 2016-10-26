# Authentication
> user signup and login

## Navigation
* [signup](#Signup) a new user

<div id="#signup"></div>
## Signup
To create a user make a **POST** request to `/api/signup`
#### required headers
 * `Accept`: `application/json`
 * `Content-Type`: `application/json`
   
#### required body   
* `email` 
 * **type:** String   
 * **_required_**
* `username`   
 * **type:** String   
 * **min-length:** 6 characters  
 * **_required_**  
* `password` 
 * **type:** String 
 * **min-length:** 8 characters 
 * **_required_**

The slugram backend uses [Basic Authentication](https://en.wikipedia.org/wiki/Basic_access_authentication).
