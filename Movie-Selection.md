# Design

## Pick Label

&ensp; &ensp; Label which prompts the user of which category movie they are currently selecting. 

## SelectError

&ensp; &ensp; Text box where error messages appear should something go wrong. 

## Back

&ensp; &ensp; Button that moves to the previous category of movies when pressed. 

## Next 

&ensp; &ensp; Button that moves to the next category of movies when pressed. 

## Profile

&ensp; &ensp; Button that navigates to the `Profile Screen` when pressed. 

## Movies1-Movies5

&ensp; &ensp; Data viewer lists that view all the movies of a certain category (1-5), based on what the current category is. 

# Blocks

## Variables

### &ensp; App

#### current category

&ensp; &ensp; Keeps track of what category of movies the user is currently picking from (1-5). 

#### choices

&ensp; &ensp; Boolean to keep track of if the user has selected movie choices or not. 

## Functions

### check choices

&ensp; &ensp; Makes sure the choices that each user has picked are all valid. 

## Other Blocks

### when `Movie Selection` Opens (1)

&ensp; &ensp; Changes the background color to what the user picked previously in the profile screen. 

### when `Movie Selection` Opens (2)

&ensp; &ensp; If the time span is specific enough, it will prompt the user to come back later, as we are currently working on shifting the movies from one area to another. Otherwise, it displays the `Movies1` data viewer list, so the user can start selecting movies. 

### when `Movies1` - `Movies5` Click

&ensp; &ensp; Depending on which category of movies' data list viewer is currently visible, whatever movie option the user selected will be saved as that category's selection for that user. 

### when `Profile` Click

&ensp; &ensp; When the `Profile` button is pressed, navigates to the `Profile Screen`. 

### when `Next` Click

&ensp; &ensp; When the `Next` button is pressed, moves to the next category of movies. 

### when `Back` Click

&ensp; &ensp; When the `Back` button is pressed, moves to the previous category of movies. 