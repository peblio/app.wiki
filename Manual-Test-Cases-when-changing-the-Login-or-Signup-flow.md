# Login Using Peblio

1) **Test Case 1 - Log in using peblio - Success**
> * Given a registered user with peblio
> * Click on Login button,
> * Enter valid username and password
> * Clicks on Submit button
> * RESULT : Then user should be successfully signed in into their peblio account

2) **Test Case 2 - Log in using peblio - Failure**
> * Given a registered user with peblio
> * When clicks on Login button
> * And Enter valid username but invalid password
> * And clicks on Submit button
> * RESULT : Then user should not be signed in into their peblio account
> * RESULT : And should see an error "Login failed"

3) **Test Case 3 - Log in using peblio - Failure**
> * Given a registered user with peblio
> * When clicks on Login button
> * And Enter invalid username but valid password
> * And clicks on Submit button
> * RESULT : Then user should not be signed in into their peblio account
> * RESULT : And should see an error "Login failed"

# Login Using Google

1) **Test Case 1 - Log in using Google - Success**
> * Given a registered user with peblio using Google Sign in 
> * When clicks on Login button
> * And Clicks on Sign in with Google
> * And selects a valid signed in google account when prompted
> * Then user should be successfully signed in into their peblio account

2) **Test Case 2 - Log in using Google - Failure**
> * Given a registered user with peblio using Google Sign in 
> * When clicks on Login button
> * And Clicks on Sign in with Google
> * And selects an invalid signed in google account when prompted
> * Then user should see an error "Google Login error. Please try again after sometime."

# Sign up using Peblio

* Given landing page has been loaded
 When visitor clicks on Signin
 And selects Student and agrees on Terms and Conditions and clicks Next button
 And selects Birth Month as March and selects Birth Year as 1980 and clicks Next button
 And enters a username that has not been taken already and clicks Next button
 And clicks on Sign up with Peblio button
 And enters valid email and password and confirms password
 And clicks on Sign up with Peblio 
 Then visitor should be successfully registered as user
 And should be taken to the dashboard

* Given landing page has been loaded
 When visitor clicks on Signin
 And selects Student and agrees on Terms and Conditions and clicks Next button
 And selects Birth Month as March and selects Birth Year as 1980 and clicks Next button
 And enters a username that has already been taken and clicks Next button
 Then visitor should be an error "Username not available! Please try again"
 And should not be registeres as a user

* Given landing page has been loaded
 When visitor clicks on Signin
 And selects Teacher and agrees on Terms and Conditions and clicks Next button
 And enters a username that has not been taken already and clicks Next button
 And clicks on Sign up with Peblio button
 And enters valid email and password and confirms password
 And clicks on Sign up with Peblio 
 Then visitor should be successfully registered as user
 And should receive email to verify account
 And should be shown message "Please check your email to finish signing up"

* Given landing page has been loaded
 When visitor clicks on Signin
 And selects Other and agrees on Terms and Conditions and clicks Next button
 And enters a username that has not been taken already and clicks Next button
 And clicks on Sign up with Peblio button
 And enters valid email and password and confirms password
 And clicks on Sign up with Peblio 
 Then visitor should be successfully registered as user
 And should receive email to verify account
 And should be shown message "Please check your email to finish signing up"

# Sign up using Google

* Given landing page has been loaded
 When visitor clicks on Signin
 And selects Other and agrees on Terms and Conditions and clicks Next button
 And enters a username that has not been taken already and clicks Next button
 And clicks on Sign up with Peblio button
 And enters valid email and password and confirms password
 And clicks on Sign up with Google 
 And selects a valid signed in google account when prompted
 Then user should be successfully signed up into peblio 
 And taken to their dashoboard

* Given landing page has been loaded
 When visitor clicks on Signin
 And selects Other and agrees on Terms and Conditions and clicks Next button
 And enters a username that has not been taken already and clicks Next button
 And clicks on Sign up with Peblio button
 And enters valid email and password and confirms password
 And clicks on Sign up with Google
 And selects an invalid signed in google account when prompted
 Then user should see an error "Google Login error. Please try again after sometime."




