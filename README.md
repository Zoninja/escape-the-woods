# Escape the Woods
*An escape room adventure game made with p5.js*

![Escape the Woods screenshot1](EtWss1.png) 

![Escape the Woods screenshot2](EtWss2.png)

![Escape the Woods screenshot3](EtWss3.png) 

## About
*Your car breaks down at 2:45 a.m. on a dark back road, and you have to explore the woods, a cabin and an abandoned gas station while avoiding the creepy figures who live there. 
To escape, find a flashlight to light your way and the tow truck's key, then make it back to the truck before the woods claim you.*

Made for *Programming for Digital Media* at the University of Central Florida as **Project 1: Adventure Game**.

## How to Play
- **[Play it in your browser](https://editor.p5js.org/Zoninja/full/QnToey-LQ)**
- **Controls:** *left-click to advance story, space to pick up items and arrow keys to move between areas.*
- **Goal:** *[Find the keys to the truck and escape the woods!]*

## Why I Made It
*I wanted to make a short horror game that feels like a scary story you get to make choices in. The idea of your car breaking down at night in the middle of the woods seemed like a simple setup that could still be creepy. I mainly wanted to practice building scenes (rooms) that connect to each other, keeping track of items the player picks up, and using those items to unlock different outcomes, like needing the flashlight to survive the path or the Crucifix to survive the girl.*

## What I Learned
- **Using a `room` variable to control the game.** Each scene is a number, and `if` / `else if` statements decide what gets drawn and what the keys do in that room.
- **Keyboard and mouse input.** Clicking moves the story forward, the arrow keys pick choices, and the space bar picks up items. I learned that newer versions of p5.js check arrow keys with `key === 'ArrowLeft'` instead of `LEFT_ARROW`.
- **Inventory with true/false variables.** Variables like `hasFlashlight` and `hasKey` change which text shows up and which paths are safe. I also used one to remember that the girl was gone, so the story doesn't repeat.
- **Loading images and sounds.** I learned how to use `loadImage` and `createAudio`, and that browsers won't play sound until the player clicks something.
- **Helper functions.** Functions like `storyText()`, `scene()` and `deathScreen()` let me reuse the same code for every room instead of copying it, and parameters let each room pass in its own text and picture.
- **Laying out text.** `textSize`, `textLeading` and text boxes helped me fit the story at the bottom of the screen so the pictures stay visible.
- **Debugging.** My game crashed when you clicked before the images loaded, because I'd left out `if` checks. I fixed it by making the game wait for everything to load first. I also learned that a missing file just shows a blank screen, so checking file names is the first step.
- **AI.** I used Claude to help debug and organize my code, and learned to read and change what it suggested.
## Code
- [View the sketch in the p5.js editor](https://editor.p5js.org/Zoninja/sketches/QnToey-LQ)
- Main code is in `sketch.js`

## Credits
Made by **Azon Bonifacio** · [Portfolio](https://zoninja.github.io/Portfolio/)
* **Images** Created using Nano Banana and edited on Photoshop.
* **Sound effects and Music** [[Freesound.org](https://freesound.org/)
