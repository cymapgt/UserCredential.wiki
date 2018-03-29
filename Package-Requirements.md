# 1) Stage One
## a) Initialization

Facilitate use of a userProfileMap that maps this services settings to the frameworks in use, e.g. Cubi, CodeIgneiter, CakePHP userprofile objects/arrays

|REQUIREMENT   |   DESIGN|DESCRIPTION|
|---|---|---|

| 1000 | The user profile is not properly initialized  |
| 1001 | The entropy object should be an array or implement ArrayAccess interface  |
| 1002 | The minimum password length hasn\'t been set  |
| 1003 | The minimum allowed consecutive character repetition hasn\'t been set  |
| 1004 | The uppercase settings must be an array containing toggle and min upper length |
| 1005 | The lowercase settings must be an array containing toggle and min lower length  |
| 1006 | The numeric settings must be an array containing toggle and min lower length  |
| 1007 | The special character settings must be an array containing toggle and min length  |
| 1008 | The entropy object should be an array or implement ArrayAccess interface  |


 | REQUIREMENT | DESIGN | DESCRIPTION |
 | The service should be initialized with an array containing username, password,hash algorithm, password_history,  date_joined array log,is_locked,time_locked, is_first_login_after_reset | private array userprofile | an array to store all the users data |
 | | final protected initializeProfile|a method which initializes the users data, as well as validate it. It is key as it initializes the service with external data. User must manipulate their userprofile map to enable this service utilize it |