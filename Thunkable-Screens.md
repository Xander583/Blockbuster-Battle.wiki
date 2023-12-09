# Thunkable Screens

&ensp;&thinsp; A comprehensive guide to everything on each screen, on both the Design and Blocks tabs

## Start

### Design

The main "title screen" so to speak for our app. 

#### BB Name2

A label which contains the title of our app, "BlockBuster Battle."

#### Image25

The logo for our app.

#### gif

A moving gif of different movies. 

#### Start Button

The button which moves the user to the login screen once pressed. 

### Blocks

#### When Start Button clicked

Block which makes user move to login screen when Start Button button is pressed. 

## Sign In

### Design

#### BB Name4

Label with name of app. 

#### Email

Label saying "Email" so the user knows where the email input box is. 

#### email_in

Text input box where user can type their email when logging in. 

#### Password

Label saying "Password" so the user knows where the email input box is. 

#### pass_in

Text input box where user can type their password when logging in. 

#### Pass Group

Grouping for password-confirmation related UI. Only appears when _creating_ an account. 

##### Confirm

Label saying "Confirm" so the user knows where the password confirmation input box is. 

##### Confirm_in

Text input box where user can type their password again to confirm it's correct when logging in. A common measure to ensure the user didn't input their password incorrectly the first time when creating an account. 

#### Save

Label so user knows where save login switch is. 

#### Save_sw

A switch that, when it's on, saves the user's login information for the next time they open the website. 

#### Sign Up or In

Button that, depending on if the user is signing in or creating an account, displays text accordingly. When pressed, it will initiate a login attempt with the user's inputted information. 

#### Swap

Button that changes the user from creating an account to logging in when pressed, or vice versa, depending on the screen's current status. 

#### Reset Password

Button that initiates a password reset attempt. A common failsafe practice for if the user forgets their password, but can still log into their email. 

#### Error Label

Button for displaying error messages if something failed to work properly (eg the user put in the wrong login information). 

### Blocks

#### Variables

##### app

###### currentlySigningUp

Keeps track of if the user is currently signing up (because otherwise they're creating an account). 

###### session email

The currently signing in user's email address. 

###### user id

The user's unique ID, which marks them as a unique user in our RTDB in firebase. 

##### stored

These variables are for both being saved in the app if the player enables the "Save_sw" switch. 

###### email

The active user's email address. 

###### password

The active user's password. 

#### Functions



#### Other Blocks



## Profile Screen

## Sign In

### Design

### Blocks

## Icon Screen

## Sign In

### Design

### Blocks

## Movie Selection

## Sign In

### Design

### Blocks

## Personal Score

## Sign In

### Design

### Blocks

## Background Color

## Sign In

### Design

### Blocks

