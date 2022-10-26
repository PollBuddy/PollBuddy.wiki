# Overview
The base url for this route is `/api/polls`.

- [/new](#new)
- [/:id/edit](#idedit)
- [/:id/delete](#iddelete)
- [/](#/)
- [/:id](#id)
- [/:id/submit](#idsubmit)
- [/:id/createQuestion](#idcreatequestion)
- [/:id/editQuestion](#ideditquestion)
- [/:id/submitQuestion](#idsubmitquestion)
- [/:id/view](#idview)
- [/:id/results](#idresults)
- [/:id/csv](#idcsv)

***

## Poll Question Types
- Multiple Choice
  - Currently supported and implemented.
- True/False
  - Unsupported, planned.
- Open Text
  - Partially supported, needs work.
- Checkbox (Single or multiple)
  - Unsupported, planned.

***

# Routes

## /new

### GET /new
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /new
Create a new poll with a requested specifications.
#### Parameters: 
- None
#### Middlewares: 
- isLoggedIn
#### Request: 
- userID (ObjectID) 
- pollData
  - title (String)
  - description (String)
  - maxAllowedChoices (Integer)
  - groupID (ObjectID)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0",
  "pollData": [
     {
        "Title": "Test",
        "Description": "Test",
        "MaxAllowedChoices": "3",
        "GroupID": "629e82c92ff95f762ebd50e1"
     }
   ]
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
Edit existing poll information.
#### Parameters: 
- None
#### Middlewares: 
- isLoggedIn
- paramValidator
#### Request: 
- userID (ObjectID) 
- pollData
  - title (String)
  - description (String)
  - maxAllowedChoices (Integer)
  - groupID (ObjectID)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0",
  "pollData": [
     {
        "Title": "Test",
        "Description": "Test",
        "MaxAllowedChoices": 3,
        "GroupID": "629e82c92ff95f762ebd50e1"
     }
   ]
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
## /:id/delete

### GET /:id/delete
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /:id/delete
Delete an existing poll.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- isLoggedIn
- paramValidator
#### Request: 
- userID (ObjectID)
- pollID (ObjectID)

Here is some sample code for a response:
```json
{
  "userID": "629e82c92ff95f762ebd50e0",
  "pollID": "629e82c92ff95f762ebd50e1"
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
### GET /
Get all polls existing data.
#### Parameters: 
- None
#### Middlewares: 
- isDevelopmentMode
#### Request: 
- None
#### Response: 
- Ok {Polls} where it returns a list of that Poll Objects.

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
    {
      "Iitle": "Test",
      "Description": "Test",
      "Group": true,
      "Creator": false,
      "RequiresLogin": false,
      "OpenTime": 24,
      "CloseTime": 26,
      "Questions": [
        "Test"
        "Test1"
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
Get all information for a certain poll.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- paramValidator
#### Request: 
- userID (ObjectID)
- pollID (ObjectID)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0",
  "pollID": "629e82c92ff95f762ebd50e1"
}
```

#### Response: 
- Ok {array} containing an array with the following information. 

| Property | Description | Type | 
| :----: | :----: | :----: | 
| Title | Title of Poll | String | 
| Description | Description of Poll | String | 
| OpenTime | Time of the Poll Opening | Integer | 
| CloseTime | Time of the Poll Closing | Integer |
| Questions | List of all Questions in the Poll | List of Strings |

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
    {
      "Title": "Test",
      "Description": "Test",
      "OpenTime": 24,
      "CloseTime": 26,
      "Questions": [
        "Test"
        "Test1"
      ]
    }
  ]
}
```

### POST /:id
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."

***
## /:id/submit

### GET /:id/submit
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /:id/submit
No post implementation.

***
## /:id/createQuestion

### GET /:id/createQuestion
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /:id/createQuestion
Create a question for an existing poll.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- isLoggedIn
- paramValidator
#### Request: 
- userID (ObjectID)
- pollID (ObjectID)
- questionData
  - answers (List of Strings)
  - maxAllowedChoices (Integer)
  - text (String)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0",
  "pollID": "629e82c92ff95f762ebd50e1",
  "questionData": [
    {
      "Answers": [
        "Test"
        "Test1"
      ] 
      "MaxAllowedChoices": 4,
      "Text": "Test"
    }
  ]
}
```

#### Response: 
- Ok {question} where question contains the following information: 

| Property | Description | Type | 
| :----: | :----: | :----: | 
| ID | Poll ID | String | 
| Text | Question Description | String | 
| Answers | List of Answer Choices | List of Strings | 
| MaxAllowedChoices | Number of Choices | Integer |
| SelectedAnswers | Answers Selected | Empty List |

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
    {
      "ID": "Test",
      "Text": "Test",
      "Answers": [
        "Test"
        "Test1"
      ]
      "MaxAllowedChoices": 3,
      "SelectedAnswers": []
    }
  ]
}
```
***
## /:id/editQuestion

### GET /:id/editQuestion
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /:id/editQuestion
Edit an existing question in a poll.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- isLoggedIn
- paramValidator
#### Request: 
- userID (ObjectID)
- pollID (ObjectID)
- questionData
  - answers (List of Strings)
  - maxAllowedChoices (Integer)
  - text (String)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0",
  "pollID": "629e82c92ff95f762ebd50e1",
  "questionData": [
    {
      "Answers": [
        "Test"
        "Test1"
      ] 
      "MaxAllowedChoices": 4,
      "Text": "Test"
    }
  ]
}
```

#### Response: 
- Ok {question} where question contains the following information: 

| Property | Description | Type | 
| :----: | :----: | :----: | 
| ID | Poll ID | String | 
| Text | Question Description | String | 
| Answers | List of Answer Choices | List of Strings | 
| MaxAllowedChoices | Number of Choices | Integer |
| SelectedAnswers | Answers Selected | Empty List |

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
    {
      "ID": "Test",
      "Text": "Test",
      "Answers": [
        "Test"
        "Test1"
      ]
      "MaxAllowedChoices": 3,
      "SelectedAnswers": []
    }
  ]
}
```
***

## /:id/submitQuestion

### GET /:id/submitQuestion
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "GET is not available for this route. Use POST."
<br> <br>
### POST /:id/submitQuestion
Submit an existing question in a poll.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- paramValidator
#### Request: 
- userID (ObjectID)
- pollID (ObjectID)
- submitData
  - answers (List of Strings)
  - id (ObjectID)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0",
  "pollID": "629e82c92ff95f762ebd50e1",
  "submitData": [
    {
      "Answers": [
        "Test"
        "Test1"
      ] 
      "id": "629e82c92ff95f762ebd50e0"
    }
  ]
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

## /:id/view

### GET /:id/view
Send questions to the poll so users can answer the poll.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- checkPollPublic
#### Request: 
- userID (ObjectID)
- pollID (ObjectID)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0",
  "pollID": "629e82c92ff95f762ebd50e1"
}
```

#### Response: 
- Ok {pollID, openQuestions}

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
    {
      "PollID": "629e82c92ff95f762ebd50e0",
      "OpenQuestions": [
        "Test"
        "Test1"
      ]
    }
  ]
}
```

### POST /:id/submitQuestion
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."

***

## /:id/results

### GET /:id/results
Get the answers to the poll.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- isLoggedIn
- paramValidator
#### Request: 
- userID (ObjectID)
- pollID (ObjectID)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0",
  "pollID": "629e82c92ff95f762ebd50e1"
}
```

#### Response: 
- Ok {title, description, questions} where questions includes the question and the result count.

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": [
    {
      "title": "Test",
      "description": "Test",
      "questions": [
        { 
          "Question": "Test",
          "AnswerChoice": "Test",
          "AnswerResponses": 23
        }
      ]
    }
  ]
}
```

### POST /:id/results
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."

***

## /:id/csv

### GET /:id/csv
Calculating the output of the poll with results in CSV format.
#### Parameters: 
- id (ObjectID)
#### Middlewares: 
- isLoggedIn
- paramValidator
#### Request: 
- userID (ObjectID)
- pollID (ObjectID)

Here is some sample code for a request:
```json
{
  "userID": "629e82c92ff95f762ebd50e0",
  "pollID": "629e82c92ff95f762ebd50e1"
}
```

#### Response: 
- Ok {csv file}

Here is some sample code for a response:
```json
{
  "ok": true,
  "result": "success",
  "data": "test.csv"
}
```

### POST /:id/csv
This route is not used. It only exists so endpoints are not dropped.
#### Response:
MethodNotAllowed: "POST is not available for this route. Use GET."