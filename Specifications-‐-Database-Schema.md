## Important Note

Poll Buddy is still very much a work in progress. It is entirely possible that this format is not fully adhered to in
the code. Every effort is being made to make the code consistent with the Wiki. This should become a non-issue in time.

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
    * This can be set by the user only at registration. If using a school to register with, this cannot be set and will
      be determined by the school.
  * UserNameLocked: Boolean
    * Determines whether or not the user can change their username
  * Email: String
    * If using a school to register with, this cannot be set and will be determined by the school.
  * EmailLocked: Boolean
    * Determines whether or not the user can change their email
  * Password: (hashed and salted) String
  * SchoolAffiliation: String
    * Should match what the schools list array in the backend has for school name.
    * By default, this field is not present. If a user registers with their school, this will be set. If a user later
      associates their account with a school, this will be set. If a user later disassociates their account with a
      school, this will be unset.
    * This likely has an affect on what the UserName field has. Associating with a school will likely clear the
      password.
  * SiteAdmin: Boolean
    * This determines if a user is a site admin, which gives access to some protected areas of the site and other functionality. 
  * ResetPasswordToken: String
    * This is created when a user tries to reset their password through the "forgot password" functionality. It's created by the backend and consists of 64 randomly generated letters and numbers in the keyspace `A-Za-z0-9`. 
  * ResetPasswordTokenExpiration: Date Object
    * This is generated alongside `ResetPasswordToken`, and is set to the current (server) time + 1 hour. 
* groups
  * _id: Auto generated MongoDB ID
  * Name: String
  * Description: String
  * Invites: Array
    * Documents containing the following values:
    * Code: String
      * 6-32 Characters, alphanumeric, user defined or auto-generated (group admin selectable), auto generated are 6
        characters only. Stored as provided when user defined, all uppercase when auto generated. Checked
        case-insensitively.
      * Checked for uniqueness before providing/saving. Checks against the poll codes as well as they occupy the same
        keyspace.
    * ValidFrom: Date
      * Optional, specifies when the code starts being valid to use to join
    * ValidTo: Date
      * Optional, specifies when the code is no longer valid to use to join
    * ValidUsers: Array
      * Optional, user `_id`s that are allowed to use this code to join
    * UseCounter
      * Int, starts at 0 and counts up each time it's used.
  * Members: Array
    * User `_id`s
  * Admins: Array
    * User `_id`s
* polls
  * _id: Auto generated MongoDB ID
  * Name: String
    * Required, minimum of 1 character, maximum of 32 characters
  * Description: String
    * Not required, maximum of 128 characters
  * RequiresLogin: Boolean
    * Set to `true` if users are required to log in first before viewing and submitting the poll. Set to `false` to allow users to view and submit to the poll without being logged in.
  * AllowResubmissions: Boolean
    * Set to `true` to allow logged in users to resubmit their answers, overwriting their old ones. Set to `false` to deny resubmissions. Polls that do not require login cannot use this option. 
  * ShowResults: Boolean
    * Set to `true` to let poll users see results after their submission, `false` to only allow poll owners to view the results. 
  * OpenTime: Date Object
    * This determines the earliest point in time that a user is able to answer a question without being rejected. Required
  * CloseTime: Date Object
    * This determines the latest point in time that a user is able to answer a question without being rejected. Required
  * ShortCodes: Array
    * Documents containing the following values:
    * Code: String
      * 6-32 Characters, alphanumeric, user defined or auto-generated (poll admin selectable), auto generated are 6
        characters only. Stored as provided when user defined, all uppercase when auto generated. Checked
        case-insensitively.
      * Checked for uniqueness before providing/saving. Checks against the group codes as well as they occupy the same
        keyspace.
    * ValidFrom: Date
      * Optional, specifies when the code starts being valid to use to join
    * ValidTo: Date
      * Optional, specifies when the code is no longer valid to use to join
    * ValidUsers: Array
      * Optional, user `_id`s that are allowed to use this code to join
    * UseCounter
      * Int, starts at 0 and counts up each time it's used.
  * OwnerUser: User `_id`
    * Optional, only used if poll is owned by a user
    * Stores the user `_id` of the user that created and admins the poll
  * OwnerGroup: Group `_id`
    * Optional, only used if poll is a part of a group
    * Stores the group `_id` of the group that the poll is a part of
  * Questions: Array
    * Documents containing the following information
    * _id: Auto generated MongoDB ID
    * Visible: Boolean
      * True if set as a question the student can see/answer, false if not.
    * QuestionText: String
    * Answers: Array
      * Answer Objects
        * _id: Auto generated MongoDB ID
        * Content: Valid types like String, int, etc.
          * NULL can be used to indicate the answer choice is open ended. This may change in the future.
        * Correct: Boolean
          * `true` if the answer is correct, `false` otherwise. 
    * MaxAllowedChoices: Int
      * This determines the maximum number of answers that a user can provide.
    * CloseTime: Date Object
      * This determines the latest point in time that a user is able to answer a question before being rejected. Optional
  * RandomizeQuestions: Boolean
    * Determines whether or not questions should be randomized when shown to the users. `true` for random, `false` for the same order as in the admin view. 
  * RandomizeAnswers: Boolean
    * Determines whether or not answers should be randomized when shown to the users. `true` for random, `false` for the same order as in the admin view. 
* poll_answers
  * _id: Auto generated MongoDB ID
  * PollID: Poll's `_id`
  * UserID: User's `_id`
    * Optional, only used if the user is logged in.
  * Answers: Array
    * Documents
    * QuestionID: String
      * Question object's `_id` from Poll
    * Answers: Array
      * Array of answer `_id`s that the user submitted
    * Correct: Boolean
      * Can be updated. Poll admin can optionally regrade answers if they have changed.

## Indexes

Indexes have been created on various fields to increase performance for common queries. Unless otherwise noted, these
are alphabetically-sorted indexes (sort order = 1). In the backend, these indexes are "created" on every startup, but
the database should silently skip creating them if they already exist.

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