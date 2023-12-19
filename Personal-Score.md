The purpose of this screen is to show the user's score from last week. 

# Design

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/9eccc0fe-c741-4fff-a82f-2b11bc417fa7)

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

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/e83dc01a-6084-4a7b-99db-f433236dc8db)

## Other Blocks

### when `Personal Score` Opens

&ensp; &ensp; Sets the background color of the screen according to what the user had previously chose. 

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/71f79a4e-433f-4040-b1ff-492f05ef6e30)

### when `Back to profile` Clicked

&ensp; &ensp; When the `Back to profile` button is pressed, navigates back to the `Profile Screen`. 

### when `Update` Click

&ensp; &ensp; Refreshes the labels on the screen to match the movie selections and score earned that is in the data source(s). 

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/6ec62e26-1950-46c0-b2fd-daa945b720b2)
