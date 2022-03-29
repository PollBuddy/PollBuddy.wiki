## Overview
The base url for this route is `/api/groups`.
- GET
  - [GET /new](#post-new)
  - [GET/:id/edit](#get-idedit)
  - [GET/:id/delete](#get-iddelete)
  - [GET /](#get-)
  - [GET /:id](#get-id)
  - [GET /:id/polls](#get-idpolls)
  - [GET /:id/users](#get-idusers)
  - [GET /:id/admins](#get-idadmins)
  - [GET /:id/join](#get-idjoin)
  - [GET /:id/leave](#get-idleave)
- POST
  - [POST /new](#post-new)
  - [POST /:id/edit](#post-idedit)
  - [POST /:id/delete](#post-iddelete)
  - [POST /](#post-)
  - [POST /:id](#post-id)
  - [POST /:id/polls](#post-idpolls)
  - [POST /:id/users](#post-idusers)
  - [POST /:id/admins](#post-idadmins)
  - [POST /:id/join](#post-idjoin)
  - [POST /:id/leave](#post-idleave)

## GET

### GET /new
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "GET is not available for this route. Use POST."

***

### GET /:id/edit
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "GET is not available for this route. Use POST."

***

### GET :id/delete
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "GET is not available for this route. Use POST."

***

### GET /
Get all the data for every group in the database. This is a debug only endpoint
#### Request body:
*Empty*
#### Response data (Array of Object):
Each Object within the array has the following format.
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| _id | Object ID of the group. | String |  |
| Name | Name of group. | String |  |
| Instructors | Array of Instructors | Array of Strings |  |
| Polls | Array of Polls | Array of Strings |  |
| Users | Array of Users | Array of Strings |  |
| Admins | Array of Admins | Array of Strings |  |

***

### GET /:id
Get all the data for the group at the given group id
#### Request body:
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| id | Object ID of the group. | String |  |
#### Response data (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| _id | Object ID of the group. | String |  |
| Name | Name of group. | String |  |
| Instructors | Array of Instructors | Array of Strings |  |
| Polls | Array of Polls | Array of Strings |  |
| Users | Array of Users | Array of Strings |  |
| Admins | Array of Admins | Array of Strings |  |

***

### GET /:id/polls
Gets the Polls array of the group at the given group id
#### Request body:
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| id | Object ID of the group. | String |  |
#### Response data (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| Polls | Array of Polls | Array of Strings |  |

***

### GET /:id/users
Gets the Users array of the group at the given group id
#### Request body:
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| id | Object ID of the group. | String |  |
#### Response data (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| Users | Array of Users | Array of Strings |  |

***

### GET /:id/admins
Gets the Admin array of the group at the given group id
#### Request body:
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| id | Object ID of the group. | String |  |
#### Response data (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| Admins | Array of Admins | Array of Strings |  |

***

### GET /:id/join
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "GET is not available for this route. Use POST."

***

### GET /:id/leave
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "GET is not available for this route. Use POST."

***

## POST

### POST /new
Create a new group with a given name
#### Request body (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| Name | Name of the new group. | String | Needs to be between `3` to `30` characters long. |
#### Response data:
Status 200:
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| ID | Object ID of the new group. | String |  |
Status 400: Invalid request body, see error message for details
Status 500: "An error occurred while writing to the database."

***

### POST /:id/edit
Modify group information.
#### Request body (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| Action| Action to be executed (add or remove). | String| Add also acts as an edit, it overwrites anything in the passed in areas. |
| Name| Name of the group. | String |  |
| Instructors| Array of Instructors. | Array[String] |  |
| Polls| Array of poll IDs linked to the group. | Array[String] |  |
| Users | Array of users with access to the group. | Array[String] |  |
| Admins | Array of users with admin access to the group. | Array[String] |  |
#### Response data:
Status 200: "Success"
Status 400: "Invalid request body or ObjectID"
Status 500: "An error occurred while writing to the database"


***

### POST /:id/delete
Delete a group from the database
#### Request body (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| id| The id of the group to be deleted. | String |  |
#### Response data:
Status 200: "Success"
Status 400: "Invalid ID"
Status 500: "An error occurred while writing to the database"

***

### POST /
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "POST is not available for this route. Use GET.

***

### POST /:id
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "POST is not available for this route. Use GET.

***

### POST /:id/polls
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "POST is not available for this route. Use GET.

***

### POST /:id/users
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "POST is not available for this route. Use GET.

***

### POST /:id/admins
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "POST is not available for this route. Use GET.

***

### POST /:id/join
Adds a user to the group
#### Request body (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| userID| The id of the user to be added. | String |  |
| groupID| The id of the group to add the user to. | String |  |
#### Response data:
Status 200: "Success"
Status 400: "Invalid user ID" or "Invalid group ID"
Status 500: "An error occurred while accessing the database."

***

### POST /:id/leave
Removes a user from the group
#### Request body (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| userID| The id of the user to be removed. | String |  |
| groupID| The id of the group to remove the user from. | String |  |
#### Response data:
Status 200: "Success"
Status 400: "Invalid user ID" or "Invalid group ID"
Status 500: "An error occurred while accessing the database."