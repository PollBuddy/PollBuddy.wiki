## Important Note
Poll Buddy is still very much a work in progress. It is entirely possible that this format is not fully adhered to in the code. Every effort is being made to make the code consistent with the Wiki. This should become a non-issue in time. 

## Naming Scheme
* `PascalCase` for fields (APPLIES TO JSON TOO)
* `lowercased_underscoring` for collection names

## Schema Documentation Formatting
* collection_name
  * KeyName: Datatype
    * Description of what is stored

## Database Collections and Fields
* users
  * _id: Auto generated MongoDB ID
  * FirstName: String
  * FirstNameLocked: Boolean
    * Determines whether or not the user can change their first name
  * LastName: String
  * LastNameLocked: Boolean
    * Determines whether or not the user can change their last name
  * UserName: String
    * This can be set by the user only at registration. If using a school to register with, this cannot be set and will be determined by the school. 
  * UserNameLocked: Boolean
    * Determines whether or not the user can change their username
  * Email: String
    * If using a school to register with, this cannot be set and will be determined by the school. 
  * EmailLocked: Boolean
    * Determines whether or not the user can change their email
  * Password: (hashed and salted) String
  * Groups: Array
    * GroupIDs
    * Note: This is redundant with groups -> Users but will increase performance at the cost of disk space usage, which is a preferable tradeoff for our uses. 
  * SchoolAffiliation: String
    * Should match what the schools list array in the backend has for school name. 
    * By default, this field is not present. If a user registers with their school, this will be set. If a user later associates their account with a school, this will be set. If a user later disassociates their account with a school, this will be unset. 
    * This likely has an affect on what the UserName field has. Associating with a school will likely clear the password.
* groups
  * _id: Auto generated MongoDB ID
  * Name: String
  * Instructors: Array
    * InstructorIDs
  * Polls: Array
    * PollIDs
  * Users: Array
    * UserIDs
    * Note: This is redundant with users -> Groups but will increase performance at the cost of disk space usage, which is a preferable tradeoff for our uses. 
* polls
  * _id: Auto generated MongoDB ID
  * Name: String
  * Questions: Array
    * Documents containing the following information
    * _id: Auto generated MongoDB ID
    * QuestionNumber: Positive Integer (polls start at 1)
    * Visible: Boolean
      * True if set as a question the student can see/answer, false if not.
    * QuestionText: String
    * AnswerChoices: Array
      * Strings
      * Ints
      * Booleans
      * Etc?
    * CorrectAnswers: Array (can be omitted for no grading) 
      * Contains subset of AnswerChoices
* poll_answers
  * _id: Auto generated MongoDB ID
  * PollID: Poll's _id
  * UserID: User's _id
  * Answers: Array
    * Documents
    * QuestionNumber: Int
      * Question Number from Poll
    * Answer: 
      * String
      * Int
      * Boolean
      * Etc?
    * Correct: Boolean 
      * Can be updated. Poll admin can optionally regrade answers if they have changed. 

## Indexes
Indexes have been created on various fields to increase performance for common queries. Unless otherwise noted, these are alphabetically-sorted indexes (sort order = 1). In the backend, these indexes are "created" on every startup, but the database should silently skip creating them if they already exist. 

### Unique Indexes
* users
  * Email
    * Used for ensuring that multiple accounts cannot share the same email. 
  * UserName
    * Used for ensuring that multiple accounts cannot share the same user name. 

### Non-Unique Indexes
* users
  * SchoolAffiliation
    * Used for searching all users associated with a particular school. 
* poll_answers
  * PollID
    * Used for searching all poll answers for a specific poll. 
  * UserID
    * Used for searching all poll answers for a specific user. 