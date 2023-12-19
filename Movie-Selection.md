# Design

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/7f553359-67f9-4a89-9cd4-91edac5e8471)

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

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/a7cd7215-2a70-40b8-be43-b1fa3872bf21)

### when `Movie Selection` Opens (2)

&ensp; &ensp; If the time span is specific enough, it will prompt the user to come back later, as we are currently working on shifting the movies from one area to another. Otherwise, it displays the `Movies1` data viewer list, so the user can start selecting movies. 

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/d5b2379c-438a-4989-85cd-2d35c0decdd4)

### when `Movies1` - `Movies5` Click

&ensp; &ensp; Depending on which category of movies' data list viewer is currently visible, whatever movie option the user selected will be saved as that category's selection for that user. 

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/9b2f7bd8-26bc-4ea4-aa7c-0382a8dbfe9e)

### when `Profile` Click

&ensp; &ensp; When the `Profile` button is pressed, navigates to the `Profile Screen`. 

### when `Next` Click

&ensp; &ensp; When the `Next` button is pressed, moves to the next category of movies. 

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/f55af3cc-643d-4a90-a0e6-fb4bc01b2d2e)

### when `Back` Click

&ensp; &ensp; When the `Back` button is pressed, moves to the previous category of movies. 

![image](https://github.com/Xander583/Blockbuster-Battle/assets/123519150/76d22507-95fb-45b6-9b8c-b760c0119004)
