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


      array    numbers         
                       bool     toggle          
                       int       min_numbers_len         



      array   special        
                      bool     toggle        
                      int         min_special_len       
 

- final protected bool override attribute
- private initialize base entropy

## NOTES

- the lowercase settings

- toggle this on or off

- number of chars required of lower, or 0 means no restriction (at least one)

- the numbers settings

- toggle this on or off

- number of digits required of numbers, or 0 means no restriction (at least one)

- the special character settings

- toggle this on or off

- number of  special chars required of lower, or 0 means no restriction (at least one)

- allow the base entropy usage to be overridden e.g. in a case where we are not in production environment

- method to initialize the base entropy to the default settings which are a minimum requirement

- method to return the base entropy data structure

- final protected get base entropy, returns the entropy array as an array

##REQUIREMENT 2
The user defined entropy setting should be a mirror of the base entropy setting

## DESIGN
- private array attribute

- final protected set udf entropy, accepts array or object implementing Array Access interface

- final protected get udf entropy, returns the entropy array as an array

## NOTES
- store udf settings

- method to store a user array of requirements 

- return the udf entropy array as an array

  
##REQUIREMENT 3
There should be a flag that allows the use of this base password entropy setting to be overridden, to check if the udf is weaker and revert to the base, or to return an error if udf setting is not of required level

##DESIGN
- final protected set base entropy override

- final protected get base entropy override

##NOTES
- set the toggle flag that switches base entropy enforcement on or off

- get the current value of the toggle flag that switches base entropy enforcement on or off

##REQUIREMENT 4
There should be an error message string builder that brings up the error message to be returned in the exception based on the issues found in a password

##DESIGN
- private array  or implements Array Interface entropyValidationResults

- get entropyValidationResults

- final protected validate entropy

- private regex build pattern

##NOTES
- store results of the validation as we perform them one by one

- Get entropy validation results from the private array

- validate the entropy of a provided password

- build a snippet of regex for validation
