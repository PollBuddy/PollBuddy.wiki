The base url for this route is `/api/polls`.

### POST /new
Create a new poll with a specific name.
#### Request body (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| Name | Name of the new poll. | String | Needs to be between `3` to `30` characters long. |
#### Response data:
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| ID | Object ID of the new poll. | String |  |

### POST /:id/edit
Modify (add, delete, edit) questions questions of a poll with a specific id. This essentially overwrites the existing content.
#### Request body (Array of Object):
each object within the array should follow this format. Send an empty array to remove all questions.
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| QuestionNumber | Number of the question. | Number | Numbering starts at `1`. |
| QuestionText | Content of the question. | String | Cannot be empty, and should be less than `512` characters. |
| AnswerChoices | Array of possible choices or `null`. | Array[String] | Set value to `null` for open-ended. |
| CorrectAnswers | Array of correct answers or `null`. | Array[String] | Can have multiple correct answers. Set value to `null` for no-grading. |
| Visible | whether students will be able to see the graded result or not. | Boolean |  |
#### Response data:
Empty

### GET /
Get all polls data.
#### Request body:
*Empty*
#### Response data:
*Empty*

### GET /:id
Get poll data with a specified id.
#### Request body:
*Empty*
#### Response data:
*Empty*