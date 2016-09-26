# **Initialization**
## REQUIREMENT
The service should be initialized with an array containing username, password,hash algorithm, password_history,  date_joined array log,is_locked,time_locked, is_first_login_after_reset

### DESIGN
- private array userprofile

- final protected initializeProfile

#### NOTES
An array to store all the users data

A method which initializes the users data, as well as validate it. It is key as it initializes the service with external data. User must manipulate their userprofile map to enable this service utilize it 

# **Password Entropy**
## REQUIREMENT 1
The class should have a default (and base) password entropy setting, for which if any weaker one is set shall not be accepted.    

### DESIGN
    private array attribute

#### NOTES
- Store default settings

- The array indices          

***
    int min_pass_len   

#### NOTES
minimum password length

***
      array           uppercase         
                      bool         toggle    
                      int              min_upper_len    

#### NOTES
- the uppercase settings
- toggle this on or off
- number of chars required of upper, or  means no restriction (at least one)

***

      array   lowercase         
                      bool     toggle         
                      int         min_lower_len
           
#### NOTES
- the lowercase settings

- toggle this on or off

- number of chars required of lower, or 0 means no restriction (at least one)

***
      array    numbers         
                       bool     toggle          
                       int       min_numbers_len         

#### NOTES
- the numbers settings

- toggle this on or off

- number of digits required of numbers, or 0 means no restriction (at least one)

***
      array   special        
                      bool     toggle        
                      int         min_special_len 
      
#### NOTES
- the special character settings

- toggle this on or off

- number of  special chars required of lower, or 0 means no restriction (at least one) 

***
       Final protected bool override attribute
#### NOTE

- allow the base entropy usage to be overridden e.g. in a case where we are not in production environment

***

       Private initialize base entropy
#### NOTE

- method to initialize the base entropy to the default settings which are a minimum requirement

***

       Final protected get base entropy, returns the entropy array as an array
#### NOTE

- method to return the base entropy data structure

***

##REQUIREMENT 2
The user defined entropy setting should be a mirror of the base entropy setting

## DESIGN
       Private array attribute
#### NOTE
- store udf settings

***
       Final protected set udf entropy, accepts array or object implementing Array Access interface

#### NOTE
- method to store a user array of requirements

***
       Final protected get udf entropy, returns the entropy array as an array

#### NOTE
- return the udf entropy array as an array

***

## REQUIREMENT 3
There should be a flag that allows the use of this base password entropy setting to be overridden, to check if the udf is weaker and revert to the base, or to return an error if udf setting is not of required level

### DESIGN

       Final protected set base entropy override

#### NOTE
- set the toggle flag that switches base entropy enforcement on or off

***
       Final protected get base entropy override

#### NOTE
- get the current value of the toggle flag that switches base entropy enforcement on or off

***

##REQUIREMENT 4
There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found in a password

##DESIGN

       Private array  or implements Array Interface entropyValidationResults

#### NOTE
- store results of the validation as we perform them one by one

***

       Get entropyValidationResults

#### NOTE
- Get entropy validation results from the private array

***
       
       Final protected validate entropy

##### NOTE
- validate the entropy of a provided password

***

       Private regex build pattern

#### NOTE
- build a snippet of regex for validation

***
# **Simultaneous Logins**

## REQUIREMENT 1
Add ability to choose number of simultaneous logins allowed for users

### DESIGN

        Private userSimultaneousLogins (with setter and getter)

#### NOTE
- Attribute that stores the users simultanesous login limit, whose default is 1

***
        Private groupSimultaneousLogin (with setter and getter)

#### NOTE
- Attribute that stores the groups simultanesous login limit, whose default is 
0 (all users in a group can access)

***
        Private maxUserSimultaneousLogins (with setter and getter)

#### NOTE
- Attribute that stores maximum simultaneous logins user can have. This defaults to 2

***
        Private maxGroupSimultaneousLogins (with setter and getter)
#### NOTE
- Attribute that stores maximum simultanesous logins group users can have. This defaults to 0. No maximum (allow all users in the group)

***

## REQUIREMENT 2
There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found the maximum allowed logins

### DESIGN
        Private array or implements Array Interface maxloginValidationResults

#### NOTE
- store results of the validation as we perform them one by one

***
        Get maxloginValidationResults

#### NOTE
- Get entropy validation results from the private array

***
        Final protected validate Maxlogins

#### NOTE
- validate the validity of  the max logins

***
# **Login Devices**
## REQUIREMENT 1
Add ability to choose the  particular devices users are supposed to log in from

### DESIGN
        Private array / (Implements ArrayInterface) userDevices (with setter and getter)

#### NOTE
- Attribute that stores the devices user is allowed to login from . Default is 1, which means any device. 0 means none of the devices in a device group. Device groups are OS (operating system), Browsers, Tablets, Mobiles

***
        Private array / (Implements ArrayInterface) groupDevices (with setter and getter)

#### NOTE
- Attribute that stores the devices user is allowed to login from. Default is 1, which means any device. 0 means none of the devices in a device group. Device groups are OS (operating system), Browsers, Tablets, Mobiles. All user groups will be analyzed and the strongest group chosen e.g. guest profile cannot overdo stronger profile

***
## REQUIREMENT 2
There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found the allowed login devices

### DESIGN
        Private array or implements Array Interface userdeviceValidationResults

#### NOTE
- store results of the validation as we perform them one by one

***
        Get userdeviceValidationResults

#### NOTE
- Get user device validation results from the private array

***
        Final protected validate userDevices

#### NOTE
- Validate the validity of  the allowed devices

***
# **Login Host / IP**
## REQUIREMENT 1
Add ability to choose user allowed login IP/host

### DESIGN
        Private array / (Implements ArrayInterface) userHosts (with setter and getter)
#### NOTE
- Attribute that stores the hosts a user is allowed to log in from. Can be IP addresses or host names. (We’ll need to call helper function to validate these names). These supercede group settings Should have two indices
  - hosts
  - addresses

***
        Private array / (Implements ArrayInterface) groupHosts (with setter and getter)
#### NOTE
- Attribute that stores the hosts a group is allowed to log in from. Can be IP addresses or host names (We’ll need to call helper function to validate these names). 

***
## REQUIREMENT 2
There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found the allowed login hosts
### DESIGN
        Private array or implements Array Interface hostValidationResults
#### NOTE
- Store results of the validation as we perform them one by one

***
        Get hostValidationResults
#### NOTE
- Get user device validation results from the private array

***
        Final protected validate userHosts
#### NOTE
- validate the validity of  the allowed devices

***
# **Allowed Login Days and Time, and Tenor**

## REQUIREMENT 1
Add ability to choose user  allowed login days and time
### DESIGN
        Private array / (Implements ArrayInterface) userDays (with setter and getter)
#### NOTE
- The days a user is allowed to log in. These are 0-6, with 0 being Monday. Should have indices of 0,1,2,3,4,5,6

***
        Private array / (Implements ArrayInterface) groupDays (with setter and getter)
#### NOTE
- These are the days a users group is allowed to log in. These are 0-6. They will be aggregated to determine total login days e.g. can be allowed to log in monday to wed in accounts, and thur to fri in risk (intern), cummulating in mon to fri access

***
        Private array / (Implements ArrayInterface) userTime (with setter and getter)
#### NOTE
- The start and end time of a users log in allowance. Array indices are “start” and “end”, which take time string e.g. 07:00 and 23:59. These supercede group times

***
        Private array / (Implements ArrayInterface) groupTime (with setter and getter)
#### NOTES
- The start and end time of a users log in allowance. Array indices are “start” and “end”, which take time string e.g. 07:00 and 23:59

- Stage 2: Allow identifyign which group profile is in the current session, including resolving conflicts with multiple groups allowed based on day and time. Before that, users must belong to one group

***
       Private integer userTenor (with setter and getter)
#### NOTE
- This is an integer, representing the users tenor. 0 means permanent user, and is the default. It supercedes group tenor

***
        Private integer groupTenor (with setter and getter)
#### NOTE
- This is an integer, representing the  groups tenor. 0 means permanent users and is the default.

***
## REQUIREMENT 2
There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found the login days allowed
### DESIGN
         Private array or implements Array Interface hostValidationResults
#### NOTE
- store results of the validation as we perform them one by one

***
        Get hostValidationResults
#### NOTE
- Get user device validation results from the private array

***
        Final protected validate userHosts
#### NOTE
- validate the validity of  the allowed devices

***
# **Password reset application (EXTENDS i) Password Entropy)**

## REQUIREMENT 1
Add ability to reset a usesrs password
### DESIGN
        Private string defaultPassword (with setter and getter)
#### NOTE
- The default password to which users passwords are set

***
        Private string resetPassword (with setter and getter)
#### NOTES
- A reset password, manually typed in by the admin, or generated by system random password generator
- Stage 2. Allow inbuilt random password generator, configurable to varioius entropies

***

## REQUIREMENT 2
There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found the login days allowed
### DESIGN
        Private array or implements Array Interface resetValidationResults
#### NOTE
- store results of the validation as we perform them one by one

***
        Get resetValidationResults
#### NOTE
- Get user device validation results from the private array

***
        Final protected validate passwordReset
#### NOTE
- validate the validity of  the password reset

***

# **Ability to AUTOMATICALLY lock out a users account based on violations**
## REQUIREMENT 1
Lock out a users account (and optionally for a period of time or until an admin unlocks it) based on violation of system rules
### DESIGN
        Private integer secondsLockout (with setter and getter)
#### NOTE
- The number of seconds for which to lockout a users account

***
        Private integer attemptsThreshhold (with setter and getter)
#### NOTE
- The threshhold of user login attempts at which a users account is locked out

***
        Private array or implements Array Interface userLockoutRules
#### NOTES
- The sytem rules for which a user may be locked out for. have indices for 
   - attempts
   - location

- The attempts counter must be incremented on each violation of rules in all validations. And the lockoutValidationResults method called to evaluate whether the user account should be locked

***
        Private function lockUser
#### NOTE
- Lock the user after violation of rules

***
        Protected function unlockUser
#### NOTE
- Unlock user before expiry of lock period, or on notification to administrator

***
        Private array or implements Array Interface lockoutValidationResults
#### NOTE
- store results of the validation as we perform them one by one

***
Get lockoutValidationResults
#### NOTE
- Get user lockout validation results from the private array

***
        Final protected validate lockoutt
#### NOTE
- validate the validity of  the users lockout situation

***
# **Two factor authentication and RSA One time Password and LDAP**

## REQUIREMENT 1
Implement Two factor authentication and RSA one time password option
### DESIGN
        Private integer authenticationMethod (with getters and setters)
#### NOTE
- The authentication method to use. Validate against the supported authentication methods

### DESIGN
***
        The authentication method to use. Validate against the supported authentication methods
***
        Private function setAuthenticationMethodByOS()
***
        Private function setAuthenticationMethodByBrowser()
***
        Private function setAuthenticationMethodByDevice()
***
        Private array or implements Array Interface supportedAuthenticatonMethods
#### NOTE
Indices are (defined constants or enums)
 - PASSWORD
 - LDAP
 - OATH_TOKENGRID
 - OATH_HOTP
 - OATH_TOTP
 - SECURID

***
        Protected function authenticateLogin()
#### NOTE
- This method implements strategy pattern by deciding which authentication methodology to call based on the settings

***
### DESIGNS
        Private function authenticatePasswordLogin()
***
        Private function authenticateLdapLogin()
***
        Private function authenticateOathTokengridLogin()
***
        Private function authenticateOathHotpLogin()
***
        Private function authenticateOathTotpLogin()
***
        Private function authenticateOathSecuridLogin()
***
        Private function authenticateLdapLogin()
***
        Private function authenticatePasswordLogin()
***
        Private integer attemptsThreshhold (with setter and getter)
***
        Private array or implements Array Interface userLockoutRules
***
        Private function lockUser
***
        Protected function unlockUse
***

## REQUIREMENT 2
There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found the login days allowed
### DESIGN
        Private array or implements Array Interface lockoutValidationResults
#### NOTE
- Store results of the validation as we perform them one by one

***
        Get lockoutValidationResults
#### NOTE
- Get user lockout validation results from the private array

***
        Final protected validate lockoutt
#### NOTE
- validate the validity of  the users lockout situation

***
# **Password expiry frequency component**
## REQUIREMENT 1
Password expiry frequency component
### DESIGN
        Private array passwordHistory[]
#### NOTE
- The password history of the user

***
        Private int udfPasswordValidityDays (with setter and getter)
#### NOTE
- The days for which a password is valid (with setter and getter)

***
        Private int basePasswordValidityDays
#### NOTE
- This is base validity days, which is set to 45 days. Shorter period will be used if set in udf

***
        Private int udfPasswordRepeats (with setter and getter)
#### NOTE
- User defined password repeat attempts

***
        Private int basePasswordRepeats
#### NOTE
- The base password repeats counter, which is default 5. If you use a value less than 5, then this attribute will be used as the password repeats limit

***
# **The password hash algorithm should be at least sha256**

## REQUIREMENT
The password hash algorithm should be at least sha256
### DESIGN
        Private array safeHashAlgorithms[]
#### NOTE
- Array to store safe password has algorithms. Algorithms such as md5 and sha1 will not be included

***
        Private string baseHashAlgorithm
#### NOTE
- The default hash algorithm “sha256” as at time of writing

***
        Private string udfHashAlgorithm (with setter and getter) * add other stuff like password salting etc
#### NOTE
- The user defined hash algorithm

***
# **Enforce simple password option when an admin is resetting a users account**

## REQUIREMENT
Simple password option
### DESIGN
        Private bool simplePasswordOption
#### NOTE
- Toggle simple password option on and off. The instruction that this is a password reset is if an actual user who is admin sets password for another user. Admin cannot do this for admin but merely reset the password

***
        Private string baseHashAlgorithm
#### NOTE
- The default hash algorithm “sha256” as at time of writing

***
        Private string udfHashAlgorim (with setter and getter)  * add other stuff like password salting etc
#### NOTE
- The user defined hash algorithm

***

# **Enforce password change on first log in when an admin changes a users account (not negotiable)**
## REQUIREMENT
Enforce password change on first log in when an admin changes a users account (not negotiable)
### DESIGN
        Private bool isFirstLoginAfterReset
#### NOTE
- Set to true if this is the users first login. This is determined by the system which stores this param in a secure table database side, and flushes the table often

***
        Private function verifyFirstLoginAfterReset()
#### NOTE
- Function to verify if this is the first log in after password reset

***
        Private function expirePendingReset()
#### NOTE
- Expire this password reset and set user status to suspended

***
        Private int firstLoginAfterResetWaitSeconds
#### NOTE
- Number of seconds to wait for a user to reset his account before locking it again

***
# **Enforce simple password generator**
## REQUIREMENT
Enforce simple password generator when resetting user accounts
### DESIGN
        Private bool usingSimplePassword
#### NOTE
- If set to true, allows simpler password to be set for user and skip the rigorous validation that would usually take place

***
        Private bool usingSimpleGenerator
#### NOTE
- Set to true for app to generate a simple password, which admin can then send ot user

***
        Private    intbaseSimpleGeneratorLength
#### NOTE
- The base length for a simple generated password, which is random. Should be 4 digits

***
        Private int udfSimpleGeneratorLength
#### NOTE
- Udf length for simple generated password, which is random. Will be discarded if less than 4 digits

***



