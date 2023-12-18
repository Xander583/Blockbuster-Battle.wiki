The purpose of this screen is to show what choices the user has made in each category for this week. 

# Design

## Label6 - Label10

&ensp; &ensp; Labels listing numbers 1-5 for each movie category. 

## 1* Choice - 5* Choice

&ensp; &ensp; Text labels which show the actual movie names for the corresponding movie category that's next to it. 

## Label11

&ensp; &ensp; A label letting the user know how to reset their current movie selections if they're not satisfied. 

## Reset

&ensp; &ensp; A button which will clear the user's movie selections in each category and bring the user back to the `Movie Selection` screen. 

## Back to profile1

&ensp; &ensp; Button which, when pressed, brings the user back to `Profile Screen`. 

# Blocks

## Variables

&ensp; &ensp; No variables are initialized on this screen. 

## Functions

&ensp; &ensp; No functions are defined on this screen. 

## Other Blocks

### when `Choices` Opens (1)

&ensp; &ensp; When the screen first opens, this sets the background color to that which the user chose previously. 

### when `Choices` Opens (2)

&ensp; &ensp; When the screen first opens, sets all the text labels to the user's movie selections from each category for the week. 

### when `Back to profile1` Click

&ensp; &ensp; When the `Back to profile1` button is pressed, navigates to `Profile Screen`. 

### when `Reset` Click

&ensp; &ensp; Clears the user's current movie selections from each category and navigates to `Movie Selection`. 