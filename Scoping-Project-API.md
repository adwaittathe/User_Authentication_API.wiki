# User-Authentication-API

User authentication API can be used to easily authenticate users for mobile applications.\
API's are hosted on EC2.

## Table of content
* [Get Started](#get-started)
    * [Login](#login)
    * [SignUp](#signup)
    * [Get User Details](#get-user-details)
    * [Update User](#update-user)
    * [Delete User](#delete-user)
* [References](#references)

## Get Started
User-Authentication-API can be used to login, signup user and get user specific information.
> In the examples on this page, you would replace [TOKEN] with the token returned by this API after user SignUp/Login.
### Login 
> http://ec2-18-234-241-134.compute-1.amazonaws.com/api/user/login
* Method - Post 
* Request Payload - 
   ```
   {
     "email" : "chandler@gmail.com",
     "password" : "123456"
   }
   ```
* Response Payload- 
   ```{
       "status": 200,
       "id": "5d8b97164dfcab1a47b215ed",
       "token":"[TOKEN]",
       "name": "Chandler Bing",
       "email": "chandler@gmail.com"
   }
   ```

* Status codes -
   * 200 - success
   * 400 - Invalid email/password
