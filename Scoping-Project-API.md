# Scoping Project API

API can be used to easily authenticate users for mobile applications.The server is hosted on AWS EC2.

## Table of content
* [Get Started](#get-started)
    * [Login](#login)
    * [Get Judge Profile](#get-judge-profile)
    * [Update User](#update-user)
    * [Delete User](#delete-user)
* [References](#references)

## Get Started
User-Authentication-API can be used to login, signup user and get user specific information.
> In the examples on this page, you would replace [TOKEN] with the token returned by this API after user SignUp/Login.
### Login 
> http://ec2-54-86-229-201.compute-1.amazonaws.com/api/user/login
* Method - Post 
* Request Payload - 
   ```
   {
     "email" : "chandler@gmail.com",
     "password" : "123456"
   }
   ```
* Response Payload- 
   ``` 
   {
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



### Get Judge Profile 
> http://ec2-54-86-229-201.compute-1.amazonaws.com/api/scoping/getJudgeProfile
* Method - POST
* Request Payload(Header) -
```
“token” :[TOKEN]
```
* Response Payload- 
```
{
    "status": 200,
    "userId": "5dcb237b66978d3752729a04",
    "firstName": "Chandler",
    "lastName": "Bing",
    "email": "chandler1@gmail.com",
    "gender": "Male",
    "contactNo": "7047059630",
    "age": "25",
    "createdAt": "2019-11-12T21:26:19.118Z"
}
```

* Status codes - 
   * 200 - success
   * 400 - Access denied. Token not provided
   * 401 - Invalid token

