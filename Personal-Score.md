The purpose of this screen is to show the user's score from last week. 

# Design

## Label1 - Label5

&ensp; &ensp; Labels marking 1-5, the numbers of each category of movie. 

## 1* Movie - 5* Movie

&ensp; &ensp; Test boxes for the names for each of the movies that the user has selected. 

## 1* box - 5* box

&ensp; &ensp; Text boxes for the "scores" (incomes from the week) of each of the movies the user selected last week. 

## Update

&ensp; &ensp; Button that when pressed, refreshes each of the movies from each category, putting up-to-date scoring information on the screen. 

## Back to profile

&ensp; &ensp; Button that when pressed, brings the user back to the `Profile Screen`. 

# Blocks

## Variables

### App

#### &ensp; found

&ensp; &ensp; Used by `getRow` function to find the right location of where a movie is stored. 

#### &ensp; row

&ensp; &ensp; Used by `getRow` function to keep track of which row it's currently on. 

## Functions

### getRow

&ensp; &ensp; Takes in a movie choice, and sets `row` to the row (in the data sources with the movies) that the given movie choice is in. 

## Other Blocks

### when `Personal Score` Opens

&ensp; &ensp; Sets the background color of the screen according to what the user had previously chose. 

### when `Back to profile` Clicked

&ensp; &ensp; When the `Back to profile` button is pressed, navigates back to the `Profile Screen`. 

### when `Update` Click

&ensp; &ensp; Refreshes the labels on the screen to match the movie selections and score earned that is in the data source(s). 