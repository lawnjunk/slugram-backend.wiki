# Authentication
> user signup and login

## Navigation
* [Signup](#signup) a new user
* [Login](#login) an existing

## <a name="signup"> </a> Signup a new user
### `/api/signup`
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

## <a name="login"> </a> Login an existing new user
### `/api/login`
To signup a user create a **GET** request to `/api/login`  

The slugram backend uses [Basic Authentication](https://en.wikipedia.org/wiki/Basic_access_authentication). 
Basic authentication requires that the client sends the header "Authorization" with the value of "Basic " and a _Base64_ encoded a string of a _username_ and _password_ separated by a colon.    

Here is an example of creating a basic authentication header in javascript.
``` Javascript 
// Using the username: adalove and the password: disco_teck100

var base64 = window.btoa("adalove:disco_teck100");
// base64 === "YWRhbG92ZTpkaXNjb190ZWNrMTAw"

var headers = {
  Authorization: "Basic " + base64
};
```


#### required headers
 * `Authorization` : `Basic YWRhbG92ZTpkaXNjb190ZWNrMTAw`
 * `Accept`: `application/json`
 * `Content-Type`: `application/json`
