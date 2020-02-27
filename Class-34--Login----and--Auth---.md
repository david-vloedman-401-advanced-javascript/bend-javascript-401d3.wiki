# Authentication and Role based Authorization

* Checking that the user is valid and logged in
* What permissions does that user have (role)?
* What portions of the application are controlled?


## <Auth />

If you created an auth component you could wrap other components which are restricted by authentication and pass the capabilities or permissions to the wrapper to which it can then apply to the child components within. 