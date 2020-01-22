# Bearer Authorization

## Why Bearer Authorization?
When you attempt to sign in a boolean returns indicating whether or not the credentials are valid. 

If your credentials are valid, you can gain access. However, every single action the user makes that requires permission will have to be validated. 

## Bearer Authorization
Rather than sending the credentials every single time a privileged action happens, it would be nice if the server would just know that the user has been validated and not have to check the credentials each time.

After the initial verification of the users identity, the server can grant that user a token with an expiration to use for privileged actions. 

