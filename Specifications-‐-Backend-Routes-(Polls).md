The base url for this route is `/api/polls`.

### POST /new
Create a new poll with a specific name.
#### Request body:
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| Name | Name of the new poll. | String | Needs to be between `3` to `30` characters long. |
#### Response data:
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| ID | Object ID of the new poll. | String |  |