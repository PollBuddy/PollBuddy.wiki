## Overview
The base url for this route is `/api/polls`.
- GET
  - [GET /new](#get-new)
  - [GET /:id/edit](#get-idedit)
  - [GET /:id/submit](#get-idsubmit)
  - [GET /pollAnswers](#get-pollAnswers)
  - [GET /:id/delete](#get-iddelete)
  - [GET /](#get-)
  - [GET /:id](#get-id)
  - [GET /:id/view](#get-idview)
  - [GET /:id/results](#get-idresults) 
- POST
  - [POST /new](#post-new)
  - [POST /:id/edit](#post-idedit)
  - [POST /:id/submit](#post-idsubmit)
  - [POST /pollAnswers](#post-pollAnswers)
  - [POST /:id/delete](#post-iddelete)
  - [POST /](#post-)
  - [POST /:id](#post-id)
  - [POST /:id/view](#post-idview)
  - [POST /:id/results](#post-idresults) 
## Poll Question Types
- Multiple Choice
  - Currently supported and implemented.
- True/False
  - Unsupported, planned.
- Open Text
  - Partially supported, needs work.
- Checkbox (Single or multiple)
  - Unsupported, planned.

## Routes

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

### GET /:id/submit
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "GET is not available for this route. Use POST."

***

### GET /pollAnswers
TODO

***

### GET /:id/delete
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "GET is not available for this route. Use POST."

***

### GET /
Get all polls data.
#### Request body:
*Empty*
#### Response data (Array of Object):
Each Object within the array as the following format.
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| id | Object ID of the poll. | String |  |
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

***

### GET /:id
Get data of a single poll with the specified id.
#### Request body:
*Empty*
#### Response data (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| id | Object ID of the poll. | String |  |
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

***

### GET /:id/view
Returns an array containing details about the currently open/available question(s) for a given poll ID.
#### Request body:
*Empty*
#### Response data (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| PollID | Object ID of the poll. | String |  |
| Questions | Array of Questions (see below) | Array | May be an empty array. |

Format of Questions.
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| QuestionNumber | Number of the question. | Number | Numbering starts at `1`. |
| QuestionText | Content of the question. | String | Cannot be empty, and should be less than `512` characters. |
| AnswerChoices | Array of possible choices or `null`. | Array[String] | Set value to `null` for open-ended. |
| MaxAllowedChoices | Maximum number of allowed choices. | Number | Numbering starts at `1`. |
| TimeLimit | Number of seconds to answer a poll question. | Number |  |
***

### GET /:id/results
Get the results of a poll with the specified id.
#### Request body:
*Empty*
#### Response data (Object):
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| id | Object ID of the poll. | String |  |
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
| Tallies | Array of the number of correct answers for each answer choice. | Array[Integer] |  |

***

## POST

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

***

### POST /:id/edit
Modify (add, delete, edit) questions of a poll with a specific id. This essentially overwrites the existing content. Sent properties will override the existing ones. Optional properties will only be updated if it is present in the request body.

Ideally for a user to edit a poll, the frontend should first call `GET /api/polls/:id` to get the questions of that poll and render it to the user. The user can then modify (add, delete, edit) questions and other properties of the poll locally in the frontend. Finally, to save the changes, call this endpoint with the modified data. To delete every questions of the poll, call this endpoint with a empty array `[]`. 

#### Request body (Array of Object):
Each object within the array should follow this format. Send an empty array to remove all questions.
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| Name | New name for the poll. | String | Optional. Must be between 3-30 characters. |
| Public | Allow anonymous submission (true) or not (false). | Boolean | Optional. |
| ShortCodes | List of shortcodes. | Array[ShortCode] | Optional. |
| Admins | Array of admins' ID who has permission to modify this poll. | Array[String] | Optional. |
| QuestionNumber | Number of the question. | Number | Numbering starts at `1`. |
| Group | Group ID that the poll belongs to. | String | Optional. |
| Questions | Array of questions. | Array[Question] | Optional. |

Format of a ShortCode:
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| Code | User-defined or auto generated short code. | String | 6-32 Characters, alphanumeric. auto generated are 6 characters only. Stored as provided when user defined, all uppercase when auto generated. Checked case-insensitively. |
| ValidFrom |  Specifies when the code starts being valid to use to join. | Date ] | Optional. |
| ValidTo |  Specifies when the code is no longer valid to use to join. | Date | Optional. |
| ValidUsers | User IDs that are allowed to use this code to join. | Array[String] | Optional. |
| UseCounter | Starts at 0 and counts up each time it's used. | Number | Must be greater than `0`. |

Format of a Question:
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| QuestionText | Content of the question. | String | Cannot be empty, and should be less than `512` characters. |
| AnswerChoices | Array of possible choices or `null`. | Array[String] | Set value to `null` for open-ended. |
| CorrectAnswers | Array of correct answers or `null`. | Array[String] | Can have multiple correct answers. Set value to `null` for no-grading. |
| Visible | whether students will be able to see the graded result or not. | Boolean |  |
#### Response data:
*Empty*
#### Possible Errors:
| Status | Description |
| -------- | ----------- |
| 400 | Invalid ID. |
| 500 | An error occurred while communicating with the database. |

***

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
| 500 | An error occurred while communicating with the database. |

***

### POST /pollAnswers
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "POST is not available for this route. Use GET.

***

### POST /:id/delete
Delete a poll from the collection of polls, using the specified poll's id 
#### Request body (Array of Object):
Each object within the array should follow this format.
| Property | Description | Type | Notes |
| -------- | ----------- | ---- | ----- |
| id | Object ID of the poll. | String |  |
#### Response data:
*Empty*
#### Possible Errors:
| Status | Description |
| -------- | ----------- |
| 500 | An error occurred while communicating with the database. |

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

### POST /:id/view
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "POST is not available for this route. Use GET.

***

### POST /:id/results
This route is not used. It only exists so endpoints are not dropped.
#### Request body:
_Empty_
#### Response data (Object):
Status 405: "POST is not available for this route. Use GET.

