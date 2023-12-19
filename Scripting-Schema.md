# Scripts

## moviefix.py

Uses a google sheets library to makes sure that the movie title information that is in our RTDB matches what we have in our google sheets. Uses an algorithm which tests the match rate of the two names in each place and allows them to persist if the rate is high enough. 

## currentmoviescrape.py (other movie scrape is legacy)

Uses an API called beautifulsoup to scrape for movie data. It gets all the movie information, such as box office success, movie titles, and dates, from boxofficemojo and fandango. It also has special functionality to parse out unnessasary information in dates (like "st" or "nd" suffixes). 

## leaderboard.py

Creates the leaderboard by-person, depending of the success of each movie. 