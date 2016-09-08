_**THE LOG IN PROCESS**_

    User visits Login View

    Login View loads Login Form

    User fills in username and password then Submits Form

    Log in Form submits data to the Log in Manager class (AJAX, POST)

    Log in Manager authenticates username / password via the PHP UserCredential package

    If authentication details have been verified Then

        Build the userProfile array as required by PHP UserCredential

        Get the users Account state from userProfile array

        If users account state is \USERCREDENTIAL_ACCOUNTSTATE_SUSPENDED then

            Load notification on user interface that account is suspended
                
            Exit

        ElseIf users account state is \USERCREDENTIAL_ACCOUNTSTATE_LOCKED2 then

            Load notification on user interface that account is locked out indefinitely for multiple illegal attempts
                  
            Exit

        ElseIf users account state is \USERCREDENTIAL_ACCOUNTSTATE_LOCKED1

            Get the boolean value of true if required seconds elapsed since account was locked has been attained, else false (provided by the processTempLockout() method in our Openbiz-Cubi plugin

            If seconds elapsed check returned true 

                Continue Processing
                  
            Else

                Load notification on user interface to user indicating the account has been temporarily locked out for illegal attempts and they should attempt to log in again in a few minutes
                  
                Exit

        ElseIf users account state is \USERCREDENTIAL_ACCOUNTSTATE_RESET or \USERCREDENTIAL_ACCOUNTSTATE_LOGGEDIN or \USERCREDENTIAL_ACCOUNTSTATE_LOGGEDOUT
                
            Try

                Validate Entropy of the Password (Provided by validateEntropy() method of the Openbiz-Cubi plugin)
                
            Catch UserCredentialException

                User interface should notify and redirect user to change the password as is not of required entropy
                
            Try

                Validate Policy of the User Profile (Provided by validatePolicy() method of Openbiz-Cubi plugin). Based on the state, it will validate for password expiry
                
            Catch UserCredentialException

                User interface should notify and redirect user to change the password due to policy restriction on the profile

            Update user account state to \USERCREDENTIAL_ACCOUNTSTATA_LOGGEDIN (provided by updateAccountState() method of the Openbiz-Cubi plugin
                
            Direct User to Home Screen

    Else if Authentication Failed

        Build the userProfile array as required by PHP UserCredential

        Get the users Account state from userProfile array

        Increment The Uses Account Failed Login state by 1 via updateUser() method of usercredentialService plugin
                
            Try

                Validate user Profile against policy (provided by ValidatePolicy method
                
            Catch

                If Exception Code is \USERCREDENTIAL_ACCOUNTOPOLICY_ATTEMPTLIMIT1 Then

                    Update users account state to \USERCREDENTIAL_ACCOUNTSTATE_LOCKED1, i.e they are temporarily locked

                ElseIf Exception Code is \USERCREDENTIAL_ACCOUNTPOLICY_ATTEMPTLIMIT2 Then

                    Update users account to \USERCREDENTIAL_ACCOUNTSTATE_LOCKED2, i.e they are indefinetly locked
                      
                Else

                    Update users account to \USERCREDENTIAL_ACCOUNTSTATE_LOGGEDOUT

            User Interface should inform user of the appropriate state of their account. If it is not yet one of the locked out states, it should invite them to attempt to log in again.
                    
            Exit

 
