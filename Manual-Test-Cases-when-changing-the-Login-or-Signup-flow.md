# Login Using Peblio

1) **Test Case 1 - Log in using peblio - Success**
> * Given a registered user with peblio
> * Click on Login button,
> * Enter valid username and password
> * Clicks on Submit button
> * RESULT : Then user should be successfully signed in into their peblio account

2) **Test Case 2 - Log in using peblio - Failure**
> * Given a registered user with peblio
> * Clicks on Login button
> * Enters valid username but invalid password
> * Clicks on Submit button
> * RESULT : Then user should not be signed in into their peblio account
> * RESULT : And should see an error "Login failed"

3) **Test Case 3 - Log in using peblio - Failure**
> * Given a registered user with peblio
> * Clicks on Login button
> * Enters invalid username but valid password
> * Clicks on Submit button
> * RESULT : Then user should not be signed in into their peblio account
> * RESULT : And should see an error "Login failed"

# Login Using Google

1) **Test Case 1 - Log in using Google - Success**
> * Given a registered user with peblio using Google Sign in 
> * Clicks on Login button
> * Clicks on Sign in with Google
> * Selects a valid signed in google account when prompted
> * RESULT : Then user should be successfully signed in into their peblio account

2) **Test Case 2 - Log in using Google - Failure**
> * Given a registered user with peblio using Google Sign in 
> * Clicks on Login button
> * Clicks on Sign in with Google
> * Selects an invalid signed in google account when prompted
> * RESULT : Then user should see an error "Google Login error. Please try again after sometime."

# Sign up using Peblio

1) **Test Case 1 - Sign in using peblio - Success**
> * Given landing page has been loaded
> * When visitor clicks on Signin
> * Selects Student and agrees on Terms and Conditions and clicks Next button
> * Selects Birth Month as March and selects Birth Year as 1980 and clicks Next button
> * Enters a username that has not been taken already and clicks Next button
> * Clicks on Sign up with Peblio button
> * Enters valid email and password and confirms password
> * Clicks on Sign up with Peblio 
> * RESULT : Then visitor should be successfully registered as user
> * RESULT : And should be taken to the dashboard

2) **Test Case 2 - Sign in using peblio - Failure**
> * Given landing page has been loaded
> * When visitor clicks on Signin
> * Selects Student and agrees on Terms and Conditions and clicks Next button
> * Selects Birth Month as March and selects Birth Year as 1980 and clicks Next button
> * Enters a username that has already been taken and clicks Next button
> * RESULT : Then visitor should be an error "Username not available! Please try again"
> * RESULT : And should not be registeres as a user

3) **Test Case 3 - Sign in using peblio - Success**
> * Given landing page has been loaded
> * When visitor clicks on Signin
> * Selects Teacher and agrees on Terms and Conditions and clicks Next button
> * Enters a username that has not been taken already and clicks Next button
> * Clicks on Sign up with Peblio button
> * Enters valid email and password and confirms password
> * Clicks on Sign up with Peblio 
> * RESULT : Then visitor should be successfully registered as user
> * RESULT : And should receive email to verify account
> * RESULT : And should be shown message "Please check your email to finish signing up"

4) **Test Case 4 - Sign in using peblio - Success**
> * Given landing page has been loaded
> * When visitor clicks on Signin
> * Selects Other and agrees on Terms and Conditions and clicks Next button
> * Enters a username that has not been taken already and clicks Next button
> * Clicks on Sign up with Peblio button
> * Enters valid email and password and confirms password
> * Clicks on Sign up with Peblio 
> * RESULT : Visitor should be successfully registered as user
> * RESULT : And should receive email to verify account
> * RESULT : And should be shown message "Please check your email to finish signing up"

# Sign up using Google

1) **Test Case 1 - Sign up using peblio - Success**
> * Given landing page has been loaded
> * When visitor clicks on Signin
> * Selects Other and agrees on Terms and Conditions and clicks Next button
> * Enters a username that has not been taken already and clicks Next button
> * Clicks on Sign up with Peblio button
> * Enters valid email and password and confirms password
> * Clicks on Sign up with Google 
> * Selects a valid signed in google account when prompted
> * RESULT : Then user should be successfully signed up into peblio 
> * RESULT : And taken to their dashoboard

2) **Test Case 2 - Sign up using peblio - Failure**
* Given landing page has been loaded
> * When visitor clicks on Signin
> * Selects Other and agrees on Terms and Conditions and clicks Next button
> * Enters a username that has not been taken already and clicks Next button
> * Clicks on Sign up with Peblio button
> * Enters valid email and password and confirms password
> * Clicks on Sign up with Google
> * Selects an invalid signed in google account when prompted
> * RESULT : Then user should see an error "Google Login error. Please try again after sometime."




