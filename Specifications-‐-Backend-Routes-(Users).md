## Note
Significantly more information to come

## Table of contents

1.  [Login/Registration Process](#loginregistration-process)
2.  [/api/users](#apiusers)
3.  [/api/users/login](#apiuserslogin)
4.  [/api/users/login/rpi](#apiusersloginrpi)
5.  [/api/users/register](#apiusersregister)
6.  [/api/users/register/rpi](#apiusersregisterrpi)
7.  [/api/users/logout](#apiuserslogout)
8.  [/api/users/me](#apiusersme)
9.  [/api/users/me/edit](#apiusersmeedit)
10. [/api/users/me/groups](#apiusersmegroups)
11. [/api/users/id/edit](#apiusersidedit)
12. [/api/users/id](#apiusersid)
13. [/api/users/id/groups](#apiusersidgroups)

## Login/Registration Process
The login and registration system is a bit complex out of necessity to handle the different ways of logging in and registering. This guide hopes to break that down into something more understandable.

There are two ways to have an account with Poll Buddy, by registering through your school, or through registering directly with Poll Buddy. Either method creates an equivalent account, but the school accounts have an extra attribute describing the school, and may have limitations on what details like your email or username are. In the future, we would like to make the school connection reversible, as well as able to be linked after registration, but this functionality is not currently available.

**If you want to register with Poll Buddy**, the process involves visiting `/register/pollbuddy/` in the frontend, filling in the requested information, and then clicking submit. This will cause JavaScript in the frontend to submit a request to the backend at POST `/api/users/register` with that information, and get back errors or a confirmation of success. Then, the frontend can store that information and finish the logging in process by redirecting to the groups page.

**If you want to register with a school**, the process involves visiting `/register/school/` in the frontend, selecting a supported school from the dropdown menu, and then clicking submit. This will cause the frontend to redirect you to the backend at GET `/api/users/register/<school shortcode>`, which will redirect you to your select school's login page. After logging in with your school, you will get redirected back to GET `api/users/register/<school shortcode>`, where the backend will process the data from the school, configure some parameters, and redirect you to `/register/school/step2`. This page will get several variables in the URL, such as a predefined username/email as applicable, which will be auto-populated on the page. After filling in the remaining information and clicking submit, JavaScript in the frontend will send this to POST `api/users/register/<school shortcode>` for validation. A series of errors or success data will be sent back, which the frontend will either display, or store and use to finish the login process by redirecting to the groups page.

**If you want to log in with Poll Buddy**, the process involves visiting `/login/pollbuddy/` in the frontend, filling in the requested information, and then clicking submit. This will cause JavaScript in the frontend to submit a request to the backend at POST `/api/users/login` with that information, and get back errors or a confirmation of success. Then, the frontend can store that information and finish the logging in process by redirecting to the groups page.

**If you want to log in with a school**, the process involves visiting `/login/school/` in the frontend, selecting a supported school from the dropdown menu, and then clicking submit. This will cause the frontend to redirect you to the backend at GET `/api/users/login/<school shortcode>`, which will redirect you to your select school's login page. After logging in with your school, you will get redirected back to GET `api/users/login/<school shortcode>`, where the backend will process the data from the school, configure some parameters, and redirect you to `/login/school/step2`. This page will get several variables in the URL, including your first/last name and username if successful, or an error message if not, which will be auto-populated on the page. This frontend page will handle displaying the error, or storing and using the data to finish the login process by redirecting to the groups page.


## /api/users/
### GET
* This route is not used. It is simply there to have some response to /api/users/
* GET Parameters: None
* POST Data: None
* Returns:
  * Status 405: `{ "result": "failure", "error": "Route is not available" }`
* Parameters:
    * {string} path - Express path
    * {callback} callback - function handler for route

### POST
* This route is not used. It is simply there to have some response to /api/users/
* GET Parameters: None
* POST Data: None
* Returns:
    * Status 405: `{ "result": "failure", "error": "Route is not available" }`
* Parameters:
    * {string} path - Express path
    * {callback} callback - function handler for route


## /api/users/login
### GET
* This route is not used. It is simply there to have some response to /api/users/login when using GET.
* GET Parameters: None
* POST Data: None
* Returns:
  * Status 405: `{ "result": "failure", "error": "GET is not available for this route. Use POST." }`
* Parameters:
    * {string} path - Express path
    * {callback} callback - function handler for route

### POST
* This route is called by frontend internal JS as part of the login with Poll Buddy process. It validates the login information, then sets up some session details and sends the frontend the relevant data.
* GET Parameters: None
* POST Data:
###
| Property | Type | Notes |
| ------------ | ----------- | ------------------------------------|
| userNameEmail |  String | Can be either the user's username or email address. The backend will figure out which it is.|
| password |  String | |

* Returns:
  * On success:
###
|Status|Description|
|------|-----------|
|200|`{ "result": "success", "data": { "firstName": "<First Name>", "lastName": "<Last Name>", "userName": "<Username>" }`|
  * On failure:
###
|Status|Description|
|------|-----------|
|401|`{ "result": "failure", "error": "Invalid credentials." }`|
|406|`{ "result": "failure", "error": "This account is associated with a school." }`|
|500|`{ "result": "failure", "error": "An error occurred while validating login details." }`|
|500|`{ "result": "failure", "error": "An error occurred while communicating with the database." }`|
* Parameters:
    * {string} path - Express path
    * {callback} callback - function handler for route

## /api/users/login/rpi
### GET
* This route is hit by the user's browser as part of the login with RPI process. It bounces the user to the CAS login portal, then that returns here and we set up some session details and send the frontend the relevant data.
* GET Parameters: None
* POST Data: None
* Returns:
  * On success:
    * A browser redirect to `/login/school/step2` with GET parameters resembling our typical backend returned data format. See format below.
    * `/login/school/step2?result=success&data={"firstName": "<First Name>", "lastName": "<Last Name>", "userName": "<Username>"}`
  * On failure:
    * A browser redirect to `/login/school/step2` with GET parameters resembling our typical error messages. Possible return values include:
    * `/login/school/step2?result=failure&error=An error occurred while communicating with the database.`
    * `/login/school/step2?result=failure&error=User is not registered.`
    * `/login/school/step2?result=failure&error=User has not logged in with RPI.`
* Parameters:
    * {string} path - Express path
    * {middleware} middleware - Express middleware to redirect the user to CAS
    * {callback} callback - function handler for data received after CAS redirection

### POST
* This route is not used. It is simply there to have some response to /api/users/login/rpi when using POST.
* GET Parameters: None
* POST Data: None
* Returns:
  * Status 405: `{ "result": "failure", "error": "POST is not available for this route. Use GET." }`
* Parameters:
    * {string} path - Express path
    * {callback} callback - function handler for route


## /api/users/register
### GET
* This route is not used. It is simply there to have some response to /api/users/register when using GET.
* GET Parameters: None
* POST Data: None
* Returns:
    * Status 405: `{ "result": "failure", "error": "GET is not available for this route. Use POST." }`
* Parameters:
    * {string} path - Express path
    * {callback} callback - function handler for route

### POST
* This route called by frontend internal JS as part of the registration with Poll Buddy process. Here, we set up some session details, validate data we were sent, save it in the database if success, and send errors if there's any problems.
* GET Parameters: None
* POST Data:
###
| Property | Type | 
| -------- | ----------- | 
| firstName |  String | 
| lastName |  String |  
| userName |  String |  
| email |  String |  
| password |  String | 

* Returns:
  * On success:
###
|Status|Description|
|------|-----------|
|200|`{ "result": "success", "data": { "firstName": "<First Name>", "lastName": "<Last Name>", "userName": "<Username>" } }`|
  * On failure:
###
|Status|Description|
|------|-----------|
|400|`{ "result": "failure", "error": "This username is already in use." }`|
|400|`{ "result": "failure", "error": "This email is already in use." }`|
|400|`{ "result": "failure", "error": "Validation failed.", "data": (errorMsg obj with keys of firstName, lastName, etc. as relevant and with value of error message) }`| 
|500|`{ "result": "failure", "error": "An error occurred while communicating with the database." }`|
* Parameters:
    * {string} path - Express path
    * {callback} callback - function handler for data received


## /api/users/register/rpi
### GET
* This route is hit by the user's browser as part of the registration with RPI process. It bounces the user to the CAS login portal, then that returns here and we set up some session details, then bounce them to /register/school/step2 with some additional data requests to finalize the registration process.
* GET Parameters: None
* POST Data: None
* Returns:
  * On success:
    * A browser redirect to `/register/school/step2?result=success&userName=<username>&email=<email>&school=rpi`
  * On failure:
    * A browser redirect to `/register/school/step2?result=failure&error=User has not logged in with RPI.`
* Parameters:
    * {string} path - Express path
    * {middleware} middleware - Express middleware to redirect the user to CAS
    * {callback} callback - function handler for data received after CAS redirection

### POST
* This route is called by frontend internal JS as part of the register with RPI process. At this point, the user is at /register/school/step2 in the frontend, and are now submitting registration data here for processing. We validate and save it in the database if success, and send errors if there's any problems.
* GET Parameters: None
* POST Data:
###
| Property |  Type |
|------|----------|
| firstName |  String |
| lastName |  String |
| userName |  String (optional, ignored) |
| email |  String (optional, ignored) |
  * Note: The optional ones are just here for consistency. Other school login systems may require those. The page in the frontend has fields that get auto-populated with this information for the user to see, but we do not want it to be overwritable, so that is why the field exists but is ignored. The backend stores an internal copy in the session that is used instead.
* Returns:
  * On success:
###
|Status|Description|
|------|-----------|
|200|`{ "result": "success", "data": {"firstName": "<First Name>", "lastName": "<Last Name>", "userName": "<Username>" } }`|
  * On failure:
###
|Status|Description|
|------|-----------|
|400|`{ "result": "failure", "error": "This username is already in use." }`|
|400|`{ "result": "failure", "error": "This email is already in use." }`|
|400|`{ "result": "failure", "error": "Validation failed.", "data": (errorMsg obj with keys of firstName, lastName, etc. as relevant and with value of error message) }`|
|500|`{ "result": "failure", "error": "An error occurred while communicating with the database." }`|
|500|`{ "result": "failure", "error": "Prerequisite data is not available." }`|
* Parameters:
    * {string} path - Express path
    * {callback} callback - function handler for data received


## /api/users/logout
### GET
* This route is called by frontend internal JS as part of the logout process. It essentially just deletes the session's userData fields. The frontend should then clear out its own cache of those values, but this is not essential for the security of the logout process, it would just give a weird and bad user experience.
* GET Parameters: None
* POST Data: None
* Returns:
  * Status 200: `{ "result": "success", "data": "User was logged out successfully." }`
* Parameters:
    * {string} path - Express path
    * {callback} callback - function handler for route


### POST
* This route is not used. It is simply there to have some response to /api/users/logout when using POST.
* GET Parameters: None
* POST Data: None
* Returns:
  * Status 405: `{ "result": "failure", "error": "POST is not available for this route. Use GET." }`
* Parameters:
    * {string} path - Express path
    * {callback} callback - function handler for route

## /api/users/me
### GET
* This route is used to retrieve user information.
* GET Parameters: None
* POST Data: None
* Returns:
  * On success:
    * Status 200: `{ "result": "success", "data": {"Email": "<Email>", "EmailLocked": boolean, "FirstName": "<First Name>", "FirstNameLocked": boolean, 
      "Groups": Array(Number of Groups), "LastName": "<Last Name>", "LastNameLocked": boolean, "Password": "<Encrypted Password>", "SchoolAffiliation": " 
      <School Affiliation>", "UserName": "<User Name>", "UserNameLocked": boolean, "_id": "<id>"} }`
  * On failure:
    * Status 400: `{ "result": "failure", "error": "Error: Invalid User, Session ID does not match any user."}`
* Parameters:
  * {string} path - Express path
  * {callback} callback - function handler for route

### POST
 * This route is not used. It is simply there to have some response to /api/users/me when using POST.
 * GET Parameters: None
 * POST Data: None
 * Returns:
   * Status 405: `{ "result": "failure", "error": "POST is not available for this route. Use GET."}`
 * Parameters:
   * {string} path - Express path
   * {callback} callback - function handler for route

## /api/users/me/edit
### GET
* This route is not used. It is simply there to have some response to /api/users/me/edit when using GET.
* GET Parameters: None
* POST Data: None
* Returns:
  * Status 405: `{ "result": "failure", "error": "GET is not available for this route. Use POST."}`
* Parameters:
  * {string} path - Express path
  * {callback} callback - function handler for route

### POST
 * This route is used to modify user information, non null parameters are set in the user's data
 * GET Parameters: None
 * POST Data:  Action: string, FirstName: string, LastName: string, UserName: string, Email: string, Password: string
 * Returns:
   * On success: Status 200
   * On failure: 
      * Status 400: `{ "result": "failure", "error": "Invalid Action | Add Field | Remove Field" }`
      * Status 500: `{ "result": "failure", "error": "Error updating database information"}`

 * Parameters:
   * {string} path - Express path
   * {callback} callback - function handler for route

## /api/users/me/groups
### GET
* This route is used to retrieve all the groups this user is a part of
* GET Parameters: None
* POST Data: None
* Returns:
  * On success: Status 200
  * On failure: Status 500: `{ "result": "failure", "error": "Error: Unable to retrieve groups from database" }`
* Parameters:
  * {string} path - Express path
  * {callback} callback - function handler for route

### POST
 * This route is not used. It is simply there to have some response to /api/users/me/groups when using POST.
 * GET Parameters: None
 * POST Data:  None
 * Returns: Status 405: `{ "result": "failure", "error": "POST is not available for this route. Use GET."}`
 * Parameters:
   * {string} path - Express path
   * {callback} callback - function handler for route

## /api/users/id/edit
### GET
* This route is not used. It is simply there to have some response to /api/users/id/edit when using GET
* GET Parameters: None
* POST Data: None
* Returns:
    * Status 405: `{ "result": "failure", "error": "GET is not available for this route. Use POST." }`
* Parameters:
    * {string} path - Express path
    * {callback} callback - function handler for route

### POST
* This route is used to modify user information
* GET Parameters: None
* POST Data:
###
|Property|Type|
|--------|----|
|FirstName|String|
|LastName|String|
|UserName|String|
|Email|String|
|Password|String|
|LogOutEverywhere|boolean|
  
* Returns:
  * On success:
    * Status 200
  * On failure:
    * Status 400
    * Status 500
* Parameters:
    * {string} path - Express path
    * {callback} callback - function handler for route

## /api/users/id
### GET
* _NOTE: This is a debug route, which will be only available when running in development mode soon._
* This route is used to get the [full user information](https://github.com/PollBuddy/PollBuddy/wiki/Specifications-%E2%80%90-User-Data) stored in the database
* GET Parameters: None
* POST Data: None
* Returns:
  * On success: Status 200: `{ Username,eMail,Password,FirstName,LastName }`
  * On failure: Status 500
* Parameters:
  * {string} path - Express path
  * {callback} callback - function handler for route

### POST
* This route is not used. It is simply there to have some response to /api/users/id when using POST
* GET Parameters: None
* POST Data: None
* Returns:
    * Status 405: `{ "result": "failure", "error": "POST is not available for this route. Use GET." }`
* Parameters:
    * {string} path - Express path
    * {callback} callback - function handler for route

## /api/users/id/groups
### GET
* This route is not used. It is simply there to have some response to /api/users/id/groups when using GET
* GET Parameters: None
* POST Data: None
* Returns:
    * Status 405: `{ "result": "failure", "error": "GET is not available for this route. Use POST." }`
* Parameters:
    * {string} path - Express path
    * {callback} callback - function handler for route

### POST
TODO




