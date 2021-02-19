## Note
Significantly more information to come


## Endpoint Return Data Format
All API endpoints should follow this general format for returning data. The exact specifics may differ, but this format should be relatively consistent.
```
{ 
  "result": "success/failure", 
  "error": "Only present if result: failure. Reasonable error message with what went wrong like 'User not authorized to perform this action', 'Group does not exist', etc."
  "data": { "data keys": "data values", ... } 
}
```