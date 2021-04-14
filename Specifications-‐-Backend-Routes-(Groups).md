## Overview
The base url for this route is `/api/groups`.
- POST
  - [POST /new](#post-new)
  - [POST /:id/edit](#post-idedit)
  - [POST /:id/delete](#post-iddelete)

### POST /new
Create a new group with a given name
#### Request body (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| Name | Name of the new group. | String | Needs to be between `3` to `30` characters long. |
#### Response data:
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| ID | Object ID of the new group. | String |  |

### POST /:id/edit
Modify group information.
#### Request body (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| Action| Action to be executed. | String| Add also acts as an edit, it overwrites anything in the passed in areas. |
| Name| Name of the group. | String |  |
| Instructors| Array of Instructors. | Array[String] |  |
| Polls| Array of poll IDs linked to the group. | Array[String] |  |
| Users | Array of users with access to the group. | Array[String] |  |
| Admins | Array of users with admin access to the group. | Array[String] |  |
#### Response data:
*Empty*

### POST /:id/delete
Delete a group from the database
#### Request body (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| id| The id of the group to be deleted. | String |  |
#### Response data:
*Empty*