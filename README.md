# Kangaroo Runner

An endless-runner browser game built with JavaScript and the p5.js / p5.play libraries. (The repo name keeps its original 2022 spelling.)

> Early work from 2022, when I was learning to code. Kept as part of my learning history — it does not reflect my current level.

## How to play

- Press **space** to jump over the stones
- Touch shrubs to collect them for **+1 point** each
- Hit a stone and the game ends — click restart to play again
- Animated kangaroo, scrolling jungle background, jump and collision sounds

## Tech

- JavaScript, HTML, CSS
- p5.js, p5.play, p5.sound (bundled in this repo)
- Camera-following gameplay, sprite animation, gravity, spawning obstacles and collectibles

## How to run

Open `index.html` in a browser, or serve the folder with any static server (for example `python3 -m http.server`) and open the page. A local server is recommended so sounds load correctly.

## What it demonstrates

Adapting a runner-game structure to a new theme, camera movement, collectible scoring separate from survival, and win/end game states.
