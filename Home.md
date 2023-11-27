# **DjangoHRManagementAPI**

The "Django HR Management API" project aims to develop an advanced REST API using the Django Python framework for human resources management in a company. This API will allow users to effectively manage employee information, including personal details, work histories, attendance records, and salary records. The API will offer strong authentication and authorization, custom reporting, email notifications, and comprehensive documentation for ease of use. API security will be ensured through practices such as token authentication and protection against common attacks. Additionally, the project will be designed to be scalable and easy to maintain, allowing the company's future growth to be managed efficiently.

## **Authentication and Authorization**

The Auth application within the project has the registration and login functionalities of the users of the *Django HR Management API*, users can only access the resources of the rest api if they are authorized

### **Registration of employees**
The register method processes user registration requests, creating a new user account if the provided data is valid. The method returns a JSON response with the user's data and a token for authentication.

![](https://github.com/CristianPerafan/DjangoHRManagementAPI/blob/main/img/register_employee.png)

### **Login**

The login method processes user login requests, authenticating the user if the provided data is valid. The method returns a JSON response a token for authorization.

![](https://github.com/CristianPerafan/DjangoHRManagementAPI/blob/main/img/login_user.png)

### **Logout**
The logout method processes user logout requests, invalidating the user's token.


### **Check token**

The check token method processes user token requests, return a JSON response with the token valid time if the provided token is valid.

![](https://github.com/CristianPerafan/DjangoHRManagementAPI/blob/main/img/test_token.png)