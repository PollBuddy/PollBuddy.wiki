# User Accounts

**Username:** 
* Minimum 3 characters, maximum 32 characters.
* Case insensitive, but store with case preserved. Convert both to lowercase for comparing. 
* Valid characters: `a-z0-9-._` (alphanumeric, underscore, dash, period).
* Regex: `^(?=.{3,32}$)[a-zA-Z0-9\-._]+$` (this is case insensitive)
* "bad words" check (check username against unapproved words dictionary (TBD)).
* By default, users are not allowed to change this after registration. If using school registration, this may be automatically set (and will have the school name as a prefix). 
  * To facilitate this, school account usernames will be formatted as such: `__<school name>_<username from school login system>`. Example: `__RPI_sisman`.
  * As a side effect, usernames starting with `__` (2 underscore characters) will be disallowed to sign up with using the Poll Buddy login system. This is designed to prevent name conflicts across the various authentication systems. 


**eMail:**
* Use [joi](https://www.npmjs.com/package/joi): `email: Joi.string().email({tlds: {allow: false}, minDomainSegments: 2}).max(320).required()`
* [Case insensitivel](https://stackoverflow.com/questions/9807909/are-email-addresses-case-sensitive), but store with case preserved. Convert both to lowercase for comparing.
* By default, users are allowed to change this after registration. If using school registration, this may be automatically set and/or locked for editing. 

**Password:** 
* Minimum 10 characters, maximum 256 characters.
* Must match exactly.
* Any unicode character *should* be valid, but handling should ensure that bad input returns an error and not a crash (think things like non-breaking space character, very weird non-standard languages, etc.).
* Disallow more than 4 of the same characters in a row.
* Ideally, also include a check for dictionary words and commonly used and/or breached passwords, but that is low priority. (TBD)
* By default, users are allowed to change this after registration. If using school registration, this cannot be set or changed. 

# User Information

**First Name:**
* Minimum 1 character, maximum 256 characters.
* Case sensitive. 
* [Any unicode character](https://stackoverflow.com/questions/421046/what-are-all-of-the-allowable-characters-for-peoples-names) *should* be valid, but handling should ensure that bad input returns an error and not a crash (think things like non-breaking space character, very weird non-standard languages, etc.).
* By default, users are allowed to change this after registration. If using school registration, this may be automatically set and/or locked for editing. 

**Last Name:** 
* Minimum 0 characters (can be left blank if not needed), maximum 256 characters.
* Case sensitive. 
* [Any unicode character](https://stackoverflow.com/questions/421046/what-are-all-of-the-allowable-characters-for-peoples-names) *should* be valid, but handling should ensure that bad input returns an error and not a crash (think things like non-breaking space character, very weird non-standard languages, etc.).
* By default, users are allowed to change this after registration. If using school registration, this may be automatically set and/or locked for editing. 
