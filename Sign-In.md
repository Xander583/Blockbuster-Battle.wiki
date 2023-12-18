# Design

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/0a736a1d-789b-4c1f-b383-850a918cad25)

## BB Name4

&ensp; &ensp; Label with name of app. 

## Email

&ensp; &ensp; Label saying "Email" so the user knows where the email input box is. 

## email_in

&ensp; &ensp; Text input box where user can type their email when logging in. 

## Password

&ensp; &ensp; Label saying "Password" so the user knows where the email input box is. 

## pass_in

&ensp; &ensp; Text input box where user can type their password when logging in. 

## Pass Group

&ensp; &ensp; Grouping for password-confirmation related UI. Only appears when _creating_ an account. 

### Confirm

&ensp; &ensp; Label saying "Confirm" so the user knows where the password confirmation input box is. 

### Confirm_in

&ensp; &ensp; Text input box where user can type their password again to confirm it's correct when logging in. A common measure to ensure the user didn't input their password incorrectly the first time when creating an account. 

## Save

&ensp; &ensp; Label so user knows where save login switch is. 

## Save_sw

&ensp; &ensp; A switch that, when it's on, saves the user's login information for the next time they open the website. 

## Sign Up or In

&ensp; &ensp; Button that, depending on if the user is signing in or creating an account, displays text accordingly. When pressed, it will initiate a login attempt with the user's inputted information. 

## Swap

&ensp; &ensp; Button that changes the user from creating an account to logging in when pressed, or vice versa, depending on the screen's current status. 

## Reset Password

&ensp; &ensp; Button that initiates a password reset attempt. A common failsafe practice for if the user forgets their password, but can still log into their email. 

## Error Label

&ensp; &ensp; Button for displaying error messages if something failed to work properly (eg the user put in the wrong login information). 

# Blocks

## Variables

### &nbsp; app

#### &ensp; currentlySigningUp

&ensp; &ensp; Keeps track of if the user is currently signing up (because otherwise they're creating an account). 

#### &ensp; session email

&ensp; &ensp; The currently signing in user's email address. 

#### &ensp; user id

&ensp; &ensp; The user's unique ID, which marks them as a unique user in our RTDB in firebase. 

### &nbsp; stored

&ensp; &ensp; These variables are for both being saved in the app if the player enables the "Save_sw" switch. 

#### &ensp; email

&ensp; &ensp; The active user's email address. 

#### &ensp; password

&ensp; &ensp; The active user's password. 

## Functions

### sign up

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/a5f8f685-2262-4956-b8cd-46bc3368958d)

&ensp; &ensp; Attempts to sign a user up based on their inputted information. Has logic to handle if things go wrong. 

### sign in

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/50f81016-7bc2-46b5-8265-c5bcea2a1ed0)

&ensp; &ensp; Attempts to log a user up based on their inputted information. Has logic to handle if things go wrong. 

## Other Blocks

### when `Swap` click

&ensp; &ensp; Changes the boolean variable that keeps track of whether the user is currently signing up or not, whenever the `Swap` button is pressed. 

### when app variable `currentlySigningUp` initializes or changes

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/b96c87a3-e36b-4b8e-bbe2-81857087bad4)

&ensp; &ensp; Changes the UI for the user depending on whether or not they are currently signing up, or signing in. 

### when `Sign In` Opens

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/6ed56eb2-458c-4858-b8ea-dd369d73f9a6)

&ensp; &ensp; When signing in, fills in the user's saved login information if they had that option enabled.

### when `Sign Up or In` Click

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/2d3d34f1-6f79-43e2-ad5d-4d243d7c37b9)

&ensp; &ensp; When the user clicks the button to sign up or in (they're the same button as described earlier), this block calls `sign up` or `sign in` depending on what option is currently selected. 

### when `Sign In` Opens

&ensp; &ensp; Sets up the admob banner when the screen opens (for testing ads, no real ads are used). 