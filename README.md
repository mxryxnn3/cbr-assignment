## What I Changed
For this assignment, I needed to make one change to make it original. 
I changed the weather being checked from:
- Old: cloudy sky, high humidity, weak wind
- New: sunny sky, normal humidity, strong wind

This shows how the system handles different weather situations.

## How It Works (in my own words)
The system has 5 past weather examples stored. When you give it new weather, 
it checks each past case and gives a similarity score (0 to 1). The case with 
the highest score is used to predict if it will rain or not.

## What I Learned
- CBR uses past experiences to solve new problems
- Similarity scoring is important for good predictions
- Changing one feature can change the prediction