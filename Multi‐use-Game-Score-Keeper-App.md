# Multi-use Game Score Keeper
## Pitch
I play lots of card games with friends, and usually just grab a piece of paper to keep score on, and keep my phone nearby to help as a calculator. Instead of using a pad of paper every time, I propose a simple score keeping app for mobile devices, with the ability to handle simple score calculations as well.

## Summary of features (optional)
- Allow tracking of multiple games
- Keep track of the score of each player
- Allow the scorekeeper to enter a score for each round, which can be positive or negative
- The input can handle math symbols, like "18+5" or "20x3" so the user doesn't have to swap back and forth between the calculator app
- Score is kept per-round, so that you can go back and edit the score from a specific round, in case of a mistake
- Have a "Game finished" button, where a pop-up will tell you who won

## Possible Architectures (optional)
This will be a frontend-only app, there is no need for a backend server, so that'll help keep things simple.
I'd propose the UI flow to look something like this:
- On app launch, you see a list of previous games you've played, ordered by when it was last updated. You'll have the option to create a new game set, and give it a name.
- After creating a game, you put in the names of the players, in the order of when they'll play. This can be changed/reordered later.
- After adding players, you'll select between "highest score wins" or "lowest score wins"
- The game begins. The scorekeeper inputs each player's score for the round. At the end of the round, the keeper presses an End Round botton to save the scores from that round
- The scorekeeper can tap on players to see and modify scores from previous rounds
- At the end of the game, the scorekeeper presses End Game, and a popup displays who the winner(s) is.