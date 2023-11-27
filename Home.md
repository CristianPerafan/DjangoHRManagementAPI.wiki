## **Authentication and Authorization**

The Auth application within the project has the registration and login functionalities of the users of the *Django HR Management API*, users can only access the resources of the rest api if they are authorized

### **Registration**
The register method processes user registration requests, creating a new user account if the provided data is valid. The method returns a JSON response with the user's data and a token for authentication.

![](./img/register_user.png)

### **Login**

The login method processes user login requests, authenticating the user if the provided data is valid. The method returns a JSON response a token for authorization.

![](./img/login_user.png)

## **Logout**
The logout method processes user logout requests, invalidating the user's token.


### **Check token**

The check token method processes user token requests, return a JSON response with the token valid time if the provided token is valid.

![](./img/test_token.png)