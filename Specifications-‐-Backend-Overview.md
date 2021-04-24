## Note
Significantly more information to come

## Overview
- [Endpoint Return Data Format](#endpoint-return-data-format)
- [Helper Function(s)](#helper-functions)
- [Middleware(s)](#middlewares)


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

### validateID(collection, id)
Check if mongo ID exists for a specific Collection. Returns a `objectID` (ready to pass into mongo queries) object if valid or `null` if ID not found. Sample usage below:
```js
// object de-structuring, only import relevant modules 
const {validateID} = require("../modules/utils");
// ...
router.get('/api/test', async (req,res) => {  // async function
  const id = await validateID("polls", req.params.id);  // check if id exists in "polls" collection
  if (!id) {  // ID not found
    return res.status(400).send(createResponse(null, "Invalid ID."));
  }
  // some code...
})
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

## Middleware(s)
### checkPollPublic()
Middleware to enforce login if the poll is not public (will return status `403` if an anonymous user attempts to call a non-public poll). A side effect of the middleware is that it will validate and attach the valid poll ID on `req.parsedID`. For this middle ware to work properly a poll ID must exists on `req.params.id`. Sample usage below:
```js
// object de-structuring, only import relevant modules 
const {checkPollPublic} = require("../modules/utils");
// ...
router.post('/api/:id', checkPollPublic, (req, res) => {  // "id" here represents poll's ID
  // this route will only be reached if the poll is public or if the poll is private and the user is logged in.
  // anonymous call with a private poll ID will be blocked by the middleware.
})
```

## Other Notes
### Poll and Group Codes
* Polls and groups can both have an array of shortcodes to link to them. See the database schema for the naming and formatting rules. 
* Poll codes would bring you straight to the poll, where things switch to using the full IDs. 
* Group codes would be for inviting you into the group. Otherwise, the full ID would be use. The frontend could handle redirecting you to the right place if you're already joined.
* Codes can be put in at `/code/<your code>` and the frontend will figure out where you need to end up. This could be a page that literally just queries the backend for the type or something and then redirects to the intended URL. 



