&ensp; &ensp; A comprehensive guide to everything on each screen, on both the Design and Blocks tabs. Split into two categories, for sanity's sake. The first part has the first 4 screens, and the second part has the last 3. 

## Start

### Design

&ensp; &ensp; The main "title screen" so to speak for our app. 

#### BB Name2

&ensp; &ensp; label which contains the title of our app, "BlockBuster Battle."

#### Image25

&ensp; &ensp; The logo for our app.

#### gif

&ensp; &ensp; A moving gif of different movies. 

#### Start Button

&ensp; &ensp; The button which moves the user to the login screen once pressed. 

### Blocks

#### When Start Button clicked

&ensp; &ensp; Block which makes user move to login screen when Start Button button is pressed. 

## Sign In

### Design

#### BB Name4

&ensp; &ensp; Label with name of app. 

#### Email

&ensp; &ensp; Label saying "Email" so the user knows where the email input box is. 

#### email_in

&ensp; &ensp; Text input box where user can type their email when logging in. 

#### Password

&ensp; &ensp; Label saying "Password" so the user knows where the email input box is. 

#### pass_in

&ensp; &ensp; Text input box where user can type their password when logging in. 

#### Pass Group

&ensp; &ensp; Grouping for password-confirmation related UI. Only appears when _creating_ an account. 

##### Confirm

&ensp; &ensp; Label saying "Confirm" so the user knows where the password confirmation input box is. 

##### Confirm_in

&ensp; &ensp; Text input box where user can type their password again to confirm it's correct when logging in. A common measure to ensure the user didn't input their password incorrectly the first time when creating an account. 

#### Save

&ensp; &ensp; Label so user knows where save login switch is. 

#### Save_sw

&ensp; &ensp; A switch that, when it's on, saves the user's login information for the next time they open the website. 

#### Sign Up or In

&ensp; &ensp; Button that, depending on if the user is signing in or creating an account, displays text accordingly. When pressed, it will initiate a login attempt with the user's inputted information. 

#### Swap

&ensp; &ensp; Button that changes the user from creating an account to logging in when pressed, or vice versa, depending on the screen's current status. 

#### Reset Password

&ensp; &ensp; Button that initiates a password reset attempt. A common failsafe practice for if the user forgets their password, but can still log into their email. 

#### Error Label

&ensp; &ensp; Button for displaying error messages if something failed to work properly (eg the user put in the wrong login information). 

### Blocks

#### Variables

##### &nbsp; app

###### &ensp; currentlySigningUp

&ensp; &ensp; Keeps track of if the user is currently signing up (because otherwise they're creating an account). 

###### &ensp; session email

&ensp; &ensp; The currently signing in user's email address. 

###### &ensp; user id

&ensp; &ensp; The user's unique ID, which marks them as a unique user in our RTDB in firebase. 

##### &nbsp; stored

&ensp; &ensp; These variables are for both being saved in the app if the player enables the "Save_sw" switch. 

###### &ensp; email

&ensp; &ensp; The active user's email address. 

###### &ensp; password

&ensp; &ensp; The active user's password. 

#### Functions

##### &ensp; sign up

&ensp; &ensp; Attempts to sign a user up based on their inputted information. Has logic to handle if things go wrong. 

##### &ensp; sign in

&ensp; &ensp; Attempts to log a user up based on their inputted information. Has logic to handle if things go wrong. 

#### Other Blocks

## Profile Screen

### Design

### Blocks

## Icon Screen

### Design

#### Images1-25

&ensp; &ensp; image boxes that hold images of movie moments for users to choose from.

### Blocks

#### When Return Button is clicked

&ensp; &ensp; Block which makes user move to the Profile Screen

#### When Image tile is clicked

&ensp; &ensp; Stores image contents into database and makes the image the users new user icon.