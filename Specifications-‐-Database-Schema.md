# Naming scheme
* `PascalCase` for fields (APPLIES TO JSON TOO)
* `lowercased_underscoring` for collection names

# Schema Documentation Formatting

* collection_name
  * KeyName: Datatype
    * Description of what is stored

# Database Collections and Fields

users
FirstName: String
LastName: String
Username: String
Email: String
Password: (hashed and salted) String
Groups: Array
GroupIDs
RCS: Boolean, default false unless RCS account, then:
omit password, use RCSID as username, and set RCS = true
groups
Name: String
Instructors: Array of InstructorIDs
Polls: Array
PollIDs
Users: Array
UserIDs
polls
Name: String
Questions: Array (ordered)
Documents//fields???
ID (needs to be manually generated) 
QuestionText: String
AnswerChoices: Array
Strings
Ints
Booleans
Etc?
CorrectAnswers: Array (can be omitted for no grading) 
Contains subset of AnswerChoices
poll_answers
_id 
PollID: ID
UserID: ID
Answers: Array
Documents
QuestionID: ID
Answer: 
String
Int
Boolean
Etc?
Correct: Boolean 
