## Overview
The base url for this route is `/api/polls`.
- POST
  - [POST /new](#post-new)
  - [POST /:id/edit](#post-idedit)
  - [POST /:id/submit](#post-idsubmit)
- GET
  - [GET /](#get-)
  - [GET /:id](#get-id)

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

Ideally for a user to edit a poll, the frontend should first call `GET /api/polls/:id` to get the questions of that poll and render it to the user. The user can then modify (add, delete, edit) questions locally in the frontend. Finally, to save the changes, call this endpoint with the modified data. To delete every questions of the poll, call this endpoint with a empty array `[]`.

#### Request body (Array of Object):
Each object within the array should follow this format. Send an empty array to remove all questions.
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| QuestionNumber | Number of the question. | Number | Numbering starts at `1`. |
| QuestionText | Content of the question. | String | Cannot be empty, and should be less than `512` characters. |
| AnswerChoices | Array of possible choices or `null`. | Array[String] | Set value to `null` for open-ended. |
| CorrectAnswers | Array of correct answers or `null`. | Array[String] | Can have multiple correct answers. Set value to `null` for no-grading. |
| Visible | whether students will be able to see the graded result or not. | Boolean |  |
#### Response data:
*Empty*

### POST /:id/submit
Submit/re-submit answer to the poll with the given `id`. Depending on the `Public` attribute of the poll it might requires sign-in. Resubmission for logged-in user will overwrite it's previous record. Anonymous resubmit will result in a new record.
#### Request body (Array of Object):
Each object within the array should follow this format.
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| QuestionID | ID of the question. | String |  |
| Answer | Answer to the question. | String | Can be `null` or empty string. |
#### Response data:
*Empty*
#### Possible Errors:
| Status | Description |
| -------- | ----------- |
| 400 | Invalid ID. |
| 403 | Sign-In required. |
| 500 | An error occurred while reading the database. |
| 500 | An error occurred while writing to the database. |

### GET /
Get all polls data.
#### Request body:
*Empty*
#### Response data (Array of Object):
Each Object within the array as the following format.
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| _id | Object ID of the poll. | String |  |
| Name | Name of poll | String |  |
| Questions | Array of Questions (see below) | Array | May be an empty array. |

Format of Questions.
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| QuestionNumber | Number of the question. | Number | Numbering starts at `1`. |
| QuestionText | Content of the question. | String | Cannot be empty, and should be less than `512` characters. |
| AnswerChoices | Array of possible choices or `null`. | Array[String] | Set value to `null` for open-ended. |
| CorrectAnswers | Array of correct answers or `null`. | Array[String] | Can have multiple correct answers. Set value to `null` for no-grading. |
| Visible | whether students will be able to see the graded result or not. | Boolean |  |

### GET /:id
Get data of a single poll with the specified id.
#### Request body:
*Empty*
#### Response data (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| _id | Object ID of the poll. | String |  |
| Name | Name of poll | String |  |
| Questions | Array of Questions (see below) | Array | May be an empty array. |

Format of Questions.
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| QuestionNumber | Number of the question. | Number | Numbering starts at `1`. |
| QuestionText | Content of the question. | String | Cannot be empty, and should be less than `512` characters. |
| AnswerChoices | Array of possible choices or `null`. | Array[String] | Set value to `null` for open-ended. |
| CorrectAnswers | Array of correct answers or `null`. | Array[String] | Can have multiple correct answers. Set value to `null` for no-grading. |
| Visible | whether students will be able to see the graded result or not. | Boolean |  |