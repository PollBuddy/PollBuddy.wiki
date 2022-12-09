# Table of Contents

1.  [Login/Registration Process](#loginregistration-process)
2.  [/](#/)
3.  [/login](#login)
4.  [/login/rpi](#loginrpi)
5.  [/register](#register)
6.  [/register/rpi](#registerrpi)
7.  [/logout](#logout)
8.  [/me](#me)
9.  [/me/edit](#meedit)
10. [/me/groups](#megroups)
11. [/forgotpassword/](#forgotpassword)
12. [/forgotpassword/submit/](#forgotpasswordsubmit)
13. [/forgotpassword/validate](#forgotpasswordvalidate)
14. [/forgotpassword/change](#forgotpasswordchange)
15. [/:id](#id)
16. [/:id/edit](#idedit)
17. [/:id/groups](#idgroups)

***

## Login/Registration Process
The login and registration system is a bit complex out of necessity to handle the different methods that Poll Buddy offers. This guide hopes to break that this process down into something more understandable.

There are two ways to have an account with Poll Buddy, by registering through your school, or through registering directly with Poll Buddy. Either method creates an equivalent account, but the school accounts have an extra attribute describing the school, and may have limitations on what details like your email or username are. In the future, we would like to make the school connection reversible, as well as able to be linked after registration, but this functionality is not currently available.

**If you want to register with Poll Buddy**, the process involves visiting `/register/pollbuddy/` in the frontend, filling in the requested information, and then clicking submit. This will cause JavaScript in the frontend to submit a request to the backend at POST `/api/users/register` with that information, and get back errors or a confirmation of success. Then, the frontend can store that information and finish the logging in process by redirecting to the groups page.

**If you want to register with a school**, the process involves visiting `/register/school/` in the frontend, selecting a supported school from the dropdown menu, and then clicking submit. This will cause the frontend to redirect you to the backend at GET `/api/users/register/<school shortcode>`, which will redirect you to your select school's login page. After logging in with your school, you will get redirected back to GET `api/users/register/<school shortcode>`, where the backend will process the data from the school, configure some parameters, and redirect you to `/register/school/step2`. This page will get several variables in the URL, such as a predefined username/email as applicable, which will be auto-populated on the page. After filling in the remaining information and clicking submit, JavaScript in the frontend will send this to POST `api/users/register/<school shortcode>` for validation. A series of errors or success data will be sent back, which the frontend will either display, or store and use to finish the login process by redirecting to the groups page.

**If you want to log in with Poll Buddy**, the process involves visiting `/login/pollbuddy/` in the frontend, filling in the requested information, and then clicking submit. This will cause JavaScript in the frontend to submit a request to the backend at POST `/api/users/login` with that information, and get back errors or a confirmation of success. Then, the frontend can store that information and finish the logging in process by redirecting to the groups page.

**If you want to log in with a school**, the process involves visiting `/login/school/` in the frontend, selecting a supported school from the dropdown menu, and then clicking submit. This will cause the frontend to redirect you to the backend at GET `/api/users/login/<school shortcode>`, which will redirect you to your select school's login page. After logging in with your school, you will get redirected back to GET `api/users/login/<school shortcode>`, where the backend will process the data from the school, configure some parameters, and redirect you to `/login/school/step2`. This page will get several variables in the URL, including your first/last name and username if successful, or an error message if not, which will be auto-populated on the page. This frontend page will handle displaying the error, or storing and using the data to finish the login process by redirecting to the groups page.

***

# Routes Overview
The base url for this route is `/api/users`.

## /

### GET /
This route is not used. It only exists so endpoints are not dropped.
#### Response:
Call to debugRoute()
<br> <br>
### POST /
This route is not used. It only exists so endpoints are not dropped.
#### Response: 
Call to debugRoute()

***

## /login

### GET /login
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /login
Leading to login with a Poll Buddy account
#### Parameters: 
- None
#### Middlewares: 
- None
#### Request: 
- userID (ObjectID) 
- userData
  - userNameEmail (String)
  - password (String)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0",
  "pollData": [
     {
        "UserNameEmail": "Test",
        "Password": "Test"
     }
   ]
}
```
#### Response: 
- Ok {}

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success"
}

```

***

## /login/rpi

### GET /login/rpi
Redirecting to login in with a RPI school account linked to Poll Buddy.
#### Parameters: 
- None
#### Middlewares: 
- rpi.bounce
#### Request: 
- userID (ObjectID) 
- pollData
  - cas_user (ID)
  - cas_return_to (ID)
  - userID (ObjectID)

Here is some sample code for a request:
```json
{
  "cas_user": "629e82c92ff95f762ebd50e0",
  "cas_return_to": "629e82c92ff95f762ebd50e0",
  "userID": "629e82c92ff95f762ebd50e0"
}
```
#### Response: 
- Redirect to RPI login page
<br> <br>
### POST /login/rpi
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."

***

## /register

### GET /register
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /register
Leading to register with a Poll Buddy account
#### Parameters: 
- None
#### Middlewares: 
- None
#### Request: 
- userID (ObjectID) 
- body
  - userName (String)
  - email (String)
  - password (String)
  - firstName (String)
  - lastName (String)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0",
  "body": [
     {
        "UserName": "Test",
        "Email": "Test",
        "Password": "Test",
        "FirstName": "John",
        "LastName": "Smith"
     }
   ]
}
```
#### Response: 
- Ok { data } where data contains first, last, and user name.

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
     {
        "firstName": "John",
        "lastName": "Smith",
        "userName": "Test"
     }
  ]
}

```

***

## /register/rpi

### GET /register/rpi
Redirecting to register with a RPI school account linked to Poll Buddy.
#### Parameters: 
- None
#### Middlewares: 
- rpi.bounce
#### Request: 
- userName (String)
- email (String)
- cas_user (ID)
- cas_return_to (ID)
- userID (ObjectID)

Here is some sample code for a request:
```json
{
  "username": "Test",
  "email": "Test",
  "cas_user": "629e82c92ff95f762ebd50e0",
  "cas_return_to": "629e82c92ff95f762ebd50e0",
  "userID": "629e82c92ff95f762ebd50e0"
}
```
#### Response: 
- Redirect to RPI login page
<br> <br>
### POST /register/rpi
This route is not used. It only exists so endpoints are not dropped.
#### Parameters: 
- None
#### Middlewares: 
- None
#### Request: 
- userID (ObjectID) 
- body
  - userName (String)
  - email (String)
  - password (String)
  - firstName (String)
  - lastName (String)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0",
  "body": [
     {
        "UserName": "Test",
        "Email": "Test",
        "Password": "Test",
        "FirstName": "John",
        "LastName": "Smith"
     }
   ]
}
```
#### Response: 
- Ok { data } where data contains first, last, and user name.

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
     {
        "firstName": "John",
        "lastName": "Smith",
        "userName": "Test"
     }
  ]
}

```

***

## /logout

### GET /logout
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /logout
Logging out a user
#### Parameters: 
- None
#### Middlewares: 
- None
#### Request: 
- userData
  - userName (String)
  - email (String)
  - password (String)
  - firstName (String)
  - lastName (String)

Here is some sample code for a request:
```json
{
  "userData": [
     {
        "UserName": "Test",
        "Email": "Test",
        "Password": "Test",
        "FirstName": "John",
        "LastName": "Smith"
     }
   ]
}
```
#### Response: 
- Ok { "User was logged out successfully" } 

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
}

```

***

## /me

### GET /me
Retrieve user information
#### Parameters: 
- None
#### Middlewares: 
- None
#### Request: 
- userData
  - userName (String)
  - email (String)
  - password (String)
  - firstName (String)
  - lastName (String)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0",
  "body": [
     {
        "UserName": "Test",
        "Email": "Test",
        "Password": "Test",
        "FirstName": "John",
        "LastName": "Smith"
     }
   ]
}
```
#### Response: 
- Ok { data } 
Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
     {
        "firstName": "Test",
        "firstNameLocked": user.FirstNameLocked,
        "lastName": "Test",
        "lastNameLocked": user.LastNameLocked,
        "userName": "Test",
        "userNameLocked": user.UserNameLocked,
        "email": "Test",
        "emailLocked": user.EmailLocked,
        "schoolAffiliation": "Test"
     }
  ]
}

```

<br> <br>
### POST /me
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."

***

## /me/edit

### GET /me/edit
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /me/edit
Editing user information
#### Parameters: 
- None
#### Middlewares: 
- None
#### Request: 
- userData
  - userName (String)
  - email (String)
  - password (String)
  - firstName (String)
  - lastName (String)

Here is some sample code for a request:
```json
{
  "userData": [
     {
        "UserName": "Test",
        "Email": "Test",
        "Password": "Test",
        "FirstName": "John",
        "LastName": "Smith"
     }
   ]
}
```
#### Response: 
- Ok { data } 
Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
     {
        "firstName": "Test",
        "firstNameLocked": user.FirstNameLocked,
        "lastName": "Test",
        "lastNameLocked": user.LastNameLocked,
        "userName": "Test",
        "userNameLocked": user.UserNameLocked,
        "email": "Test",
        "emailLocked": user.EmailLocked,
        "schoolAffiliation": "Test"
     }
  ]
}

```

***

## /me/groups

### GET /me/groups
Retrieve all the groups this user is apart of
#### Parameters: 
- None
#### Middlewares: 
- None
#### Request: 
- userData
  - userName (String)
  - email (String)
  - password (String)
  - firstName (String)
  - lastName (String)

Here is some sample code for a request:
```json
{
  "userData": [
     {
        "UserName": "Test",
        "Email": "Test",
        "Password": "Test",
        "FirstName": "John",
        "LastName": "Smith"
     }
   ]
}
```
#### Response: 
- Ok { groups } 
Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
     {
        "group1": "Test"
     }
  ]
}

```

<br> <br>
### POST /me/groups
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."

***

## /forgotpassword/

### GET /forgotpassword/
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /forgotpassword/
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."

***

## /forgotpassword/submit

### GET /forgotpassword/submit
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /forgotpassword/submit
Primes a users data to allow them to reset their password
#### Parameters: 
- None
#### Middlewares: 
- None
#### Request: 
- userName (String)
- email (String)

Here is some sample code for a request:
```json
{
   "userName": "Test",
   "email": "Test"
   
}
```
#### Response: 
- Ok { } 

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
}

```

***

## /forgotpassword/validate

### GET /forgotpassword/validate
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /forgotpassword/validate
Checks to see if a users has a matching resetPasswordToken, and then prompts them to reset their password
#### Parameters: 
- None
#### Middlewares: 
- None
#### Request: 
- userName (String)
- resetPasswordToken (String)

Here is some sample code for a request:
```json
{
   "userName": "Test",
   "resetPasswordToken": "Test"
   
}
```
#### Response: 
- Ok { } 

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
}

```

***

## /forgotpassword/change

### GET /forgotpassword/change
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /forgotpassword/change
Process of changing the password on a users account
#### Parameters: 
- None
#### Middlewares: 
- None
#### Request: 
- userName (String)
- resetPasswordToken (String)
- password (String)

Here is some sample code for a request:
```json
{
   "userName": "Test",
   "resetPasswordToken": "Test",
   "password": "Test"
}
```
#### Response: 
- Ok { } 

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
}

```

***

## /:id

### GET /:id
Retrieve full user information
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- paramValidator
#### Request: 
- userID (ObjectID)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0"
}
```
#### Response: 
- Ok { data } 
Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
     {
        "firstName": "Test",
        "firstNameLocked": user.FirstNameLocked,
        "lastName": "Test",
        "lastNameLocked": user.LastNameLocked,
        "userName": "Test",
        "userNameLocked": user.UserNameLocked,
        "email": "Test",
        "emailLocked": user.EmailLocked,
        "schoolAffiliation": "Test"
     }
  ]
}

```

<br> <br>
### POST /:id
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."

***

## /:id/edit

### GET /:id/edit
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /:id/edit
Modifying user information
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- paramValidator
#### Request: 
- userID (ObjectID)
- userData
  - userName
  - email
  - password
  - firstName 
  - lastName

Here is some sample code for a request:
```json
{
   "userID": "629e82c92ff95f762ebd50e0",
   "userData": [
     {
        "UserName": "Test",
        "Email": "Test",
        "Password": "Test",
        "FirstName": "John",
        "LastName": "Smith"
     }
   ]
}
```
#### Response: 
- Ok { } 

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
}

```

***

## /:id/groups

### GET /:id/groups
Obtains the group of users by id, and returns a network response depending on whether the network communication was successful or not
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- paramValidator
#### Request: 
- userID (ObjectID)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0"
}
```
#### Response: 
- Ok { groups } where groups holds the group information
Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
     {
        "group1": "Test",
     }
  ]
}

```

<br> <br>
### POST /:id
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."
