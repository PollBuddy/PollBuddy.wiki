## Overview
The base url for this route is `/api/groups`.

- [/new](#new)
- [/:id/edit](#idedit)
- [/:id/delete](#iddelete)
- [/](#/)
- [/:id](#id)
- [/:id/polls](#idpolls)
- [/:id/users](#idusers)
- [/:id/admins](#idadmins)
- [/:id/join](#idjoin)
- [/:id/leave](#idleave)

## /new

### GET /new
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /new
Create a new group with a given name and description.
#### Parameters: 
- None
#### Middlewares: 
- isLoggedIn
#### Request: 
- name(String) 
- description (String) 

Here is some sample code for a request:
```json
{
  "name": "Test",
  "description": "Test"
}
```
#### Response: 
- Ok {id} where id is an ObjectID

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": "629e82c92ff95f762ebd50e0"
}
```

***

## /:id/edit

### GET /:id/edit
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /:id/edit
Edit existing group information.
#### Parameters: 
- None
#### Middlewares: 
- isLoggedIn
- paramValidator
#### Request: 
- name(String) 

Here is some sample code for a request:
```json
{
  "name": "Test"
}
```

#### Response: 
- Ok {id} where id is an ObjectID

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": "629e82c92ff95f762ebd50e0"
}
```

***
## /:id/delete

### GET /:id/delete
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /:id/delete
Delete an existing group.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- isLoggedIn
- paramValidator
#### Request: 
- id (ObjectID)

Here is some sample code for a response:
```json
{
  "id": "629e82c92ff95f762ebd50e0"
}
```

#### Response: 
- Ok

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": null
}
```

***
## /

### GET /
Get all existing groups.
#### Parameters: 
- None
#### Middlewares: 
- isDevelopmentMode
#### Request: 
- None
#### Response: 
- Ok {Group} where it returns a list of Group objects.

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
    {
      "Name": "Test",
      "Description": "Test",
      "Admins": [
        "623dcdf384f2bb09c5a9ee9f",
        "623dcdf384f2bb09c5a9ee9f"
      ],
      "Polls": [
        "623dcdf384f2bb09c5a9ee9f",
        "623dcdf384f2bb09c5a9ee9f",
        "623dcdf384f2bb09c5a9ee9f"
      ],
      "Members": [
        "623dcdf384f2bb09c5a9ee9f"
      ]
    }
  ]
}
```

### POST /
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."

***
## /:id

### GET /:id
Get all existing groups.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- isLoggedIn
- paramValidator
#### Request: 
- id (ObjectID)

Here is some sample code for a request:
```json
{
  "id": "629e82c92ff95f762ebd50e0"
}
```

#### Response: 
- Ok {array} containing an array with the following information. 

| Property | Description | Type | 
| :----: | :----: | :----: | 
| Name | Name of Group | String | 
| Description | Description of Group | String | 
| isMember | Whether ID is a Member | Boolean | 
| isAdmin | Whether ID is a Admin | Boolean |

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
    {
      "Name": "Test",
      "Description": "Test",
      "isAdmin": true,
      "isMember": false
    }
  ]
}
```

### POST /:id
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."

***

## /:id/polls

### GET /:id/polls
Get all existing polls for that group.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- isLoggedIn
- paramValidator
#### Request: 
- id (ObjectID)

Here is some sample code for a response:
```json
{
  "id": "629e82c92ff95f762ebd50e0"
}
```

#### Response: 
- Ok {array} containing an array with the following information.

| Property | Description | Type | 
| :----: | :----: | :----: | 
| ID | ID of Poll | ObjectID | 
| Title | Title of Poll | String | 

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
    {
      "ID": "629e82c92ff95f762ebd50e0",
      "Title": "Test",
     
    }
  ]
}
```

### POST /:id/polls
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."

***
## /:id/members

### GET /:id/members
Get all existing members for that group.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- isLoggedIn
- paramValidator
#### Request: 
- id (ObjectID)

```json
{
  "id": "629e82c92ff95f762ebd50e0"
}
```

#### Response: 
- Ok {array} containing an array with the following information.

| Property | Description | Type | 
| :----: | :----: | :----: | 
| ID | ID of Poll | ObjectID | 
| Username | Name of User | String | 

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
    {
      "ID": "629e82c92ff95f762ebd50e0",
      "Username": "Test",
     
    }
  ]
}
```

### POST /:id/members
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."

***
## /:id/admins

### GET /:id/admins
Get all existing admins for that group.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- isLoggedIn
- paramValidator
#### Request: 
- id (ObjectID)

```json
{
  "id": "629e82c92ff95f762ebd50e0"
}
```

#### Response: 
- Ok {array} containing an array with the following information.

| Property | Description | Type | 
| :----: | :----: | :----: | 
| ID | ID of Poll | ObjectID | 
| Username | Name of Admin | String | 

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
    {
      "ID": "629e82c92ff95f762ebd50e0",
      "Username": "Test",
     
    }
  ]
}
```

### POST /:id/admins
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."

***
## /:id/join

### GET /:id/join
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /:id/join
Join an existing group.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- isLoggedIn
- paramValidator
#### Request: 
- id (ObjectID)

Here is some sample code for a request:
```json
{
  "id": "629e82c92ff95f762ebd50e0"
}
```

#### Response: 
- Ok

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": null
}
```

***
## /:id/leave

### GET /:id/leave
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /:id/join
Leave an existing group.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- isLoggedIn
- paramValidator
#### Request: 
- id (ObjectID)

Here is some sample code for a request:
```json
{
  "id": "629e82c92ff95f762ebd50e0"
}
```

#### Response: 
- Ok

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": null
}
```