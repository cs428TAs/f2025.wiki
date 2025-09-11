# Minesweeper Diffuser
## Pitch
In this game, you have a 3D polygon with a bunch of hidden mines inside it. Your goal is to find all the safe squares and isolate the bombs on this 3D shape. It would include features such as an X-ray scanner where you can see solutions to certain regions as well as freeze options where you can click faster and the bombs won't explode immediately. 

## Summary of features
You'd have a moveable 3D model that you could see all angles and numbers for. There'd be different timers that could go faster or slower based on mistakes or certain squares being clicked. There'd be an x-ray scanner and freeze options for clicking the squares.

## Possible Architectures
The front-end would handle rendering the shape and monitoring the player. There could be a web socket for players collaborating. There'd be some general login and profile/scoring info stored using REST endpoints and SQL. 

Idea: Ethan Moreno