## Note
Significantly more information to come

## Overview
- [Endpoint Return Data Format](#endpoint-return-data-format)
- [Helper Function(s)](#helper-functions)


## Endpoint Return Data Format
All API endpoints should follow this general format for returning data. The exact specifics may differ, but this format should be relatively consistent.
```json
{ 
  "result": "success/failure", 
  "error": "Only present if result: failure. Reasonable error message with what went wrong like 'User not authorized to perform this action', 'Group does not exist', etc. Please end sentences with a period for consistency.",
  "data": { "data keys": "data values", ... } 
}
```
While `result` should be always present regardless of the status code, `error` and `data` are optional depending on the endpoints.

## Helper Function(s)
### createResponse(data, error)
To make complying with the above specification simple and consistent, there exists a helper function `createResponse()` under `modules/utils.js` that handles the formatting. Sample usage below:
1. To return a success response
```js
// object de-structuring, only import relevant modules 
const {createResponse} = require("../modules/utils");
// ...
return res.status(200).send(createResponse())  // empty response
return res.status(200).send(createResponse(data))  // response with payload
```
2. To return a failure response
```js
// object de-structuring, only import relevant modules 
const {createResponse} = require("../modules/utils");
// ...
return res.status(200).send(createResponse(null, error))  // failure response must have field `error`
```

### isLoggedIn(req)
Returns `true` if logged in and `false` if not. Sample usage below:
```js
// object de-structuring, only import relevant modules 
const {isLoggedIn} = require("../modules/utils");
// ...
router.get('/api/test', (req, res) => {
  if (isLoggedIn(req)) {
    // some code...
  }
})
```