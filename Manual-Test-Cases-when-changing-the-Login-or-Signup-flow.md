# Login Using Peblio

* Given a registered user with peblio
When clicks on Login button
And Enter valid username and password
And clicks on Submit button
Then user should be successfully signed in into their peblio account

* Given a registered user with peblio
When clicks on Login button
And Enter valid username but invalid password
And clicks on Submit button
Then user should not be signed in into their peblio account
And should see an error "Login failed"

* Given a registered user with peblio
When clicks on Login button
And Enter invalid username but valid password
And clicks on Submit button
Then user should not be signed in into their peblio account
And should see an error "Login failed"

# Login Using Google

* Given a registered user with peblio using Google Sign in 
When clicks on Login button
And Clicks on Sign in with Google
And selects a valid signed in google account when prompted
Then user should be successfully signed in into their peblio account

* Given a registered user with peblio using Google Sign in 
When clicks on Login button
And Clicks on Sign in with Google
And selects an invalid signed in google account when prompted
Then user should see an error "Google Login error. Please try again after sometime."

