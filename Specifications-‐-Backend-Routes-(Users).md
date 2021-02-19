## Note
Significantly more information to come


## /api/users/login
### GET
TBD

### POST
TBD


## /api/users/login/rpi
### GET
TBD

### POST
TBD


## /api/users/register
### GET
TBD

### POST
TBD


## /api/users/register/rpi
### GET
```
{ 
  "Result": "Success/Failure", 
  "Error": "Only present if Result: Failure. Reasonable error message with what went wrong like 'User not authorized to perform this action', 'Group does not exist', etc."
  "Data": { "data keys": "data values", ... } 
}
```

### POST
```
{ 
  "Result": "Success/Failure", 
  "Error": "Only present if Result: Failure. Reasonable error message with what went wrong like 'User not authorized to perform this action', 'Group does not exist', etc."
  "Data": { "data keys": "data values", ... } 
}
```